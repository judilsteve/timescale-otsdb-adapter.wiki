## Data Schema

Before the query pipeline can be described, one must understand the data schema used. Here is a simplified model:

```sql
-- Each unique metric name is captured as a row in the metric table
create table metric (
    id smallserial primary key not null,
    name varchar(127) not null
);

-- Each unique combination of tag key/value pairs is captured as a row in the tagset table
create table tagset (
    id serial primary key not null,
    tags jsonb not null
);

create table point (
    metric_id smallint not null,
    tagset_id int not null,
    time timestamp not null,
    value double precision not null
);

create unique index point_metric_id_tagset_id_time_unique_idx on point (metric_id, tagset_id, time);
```

In reality, we have a few more columns and indices floating around to help with various miscellanea, but the above is enough to understand the fundamentals of how we store data and how our queries work.

## Query Pipeline

Standard queries (`POST /api/query`) are done in distinct stages:

1. Find all tagset IDs in the `tagset` table which match the tag filters provided
2. Find all points within the query time range with the requested metric ID and a tagset ID from the previous step
3. Aggregation and rate conversion (if requested) are done in the API layer

### Tagset Lookup

This is currently done in the API layer using an unbounded cache of tagsets. Although the `tags` column has a GIN index, and an appropriate PostGreSQL query could be drafted for any conceivable set of OpenTSDB tag filters, there are some specific optimisations afforded by the semi-specialised data structures in the tagset cache which make gathering tagset IDs from the cache much faster than fetching them from the DB, especially if there's a non-loopback network hop involved.

I may revisit this design decision at a later date: The unbounded cache could become problematic for users with extremely high cardinality of data, and ensuring appropriate cache invalidation when tagsets are deleted does involve some complexity. For the use case for which this was developed, however, the performance benefits very much justified the extra complexity.

### Fetching Points

Doing tagset lookup in a pre-pass and deferring aggregation and rate conversion to the API layer allows the actual data-point query to be extremely simple:

```sql
select tagset_id, time, value
from point
where metric_id = (select id from metric where name = @query_metric limit 1)
and tagset_id in @tagset_ids
and time >= @query_start
and time <= @query_end
```

For queries with a downsample function specified, the query is only slightly more complex, as we use timescale's [`time_bucket`](https://docs.timescale.com/api/latest/hyperfunctions/time_bucket/) and [`time_bucket_gapfill`](https://docs.timescale.com/api/latest/hyperfunctions/gapfilling/time_bucket_gapfill/) functions to downsample in the database and thus reduce wire traffic. Here's an illustrative example of how we would achieve a `5m-avg-none` OpenTSDB downsample:

```sql
select
    tagset_id,
    time_bucket(interval '5 minutes', time) as time_bucket,
    avg(value) as value
from point
where metric_id = (select id from metric where name = @query_metric limit 1)
and tagset_id in @tagset_ids
and time >= @query_start
and time < @query_end
group by tagset_id, time_bucket
```

By making our main SQL query simple and consistent, we make it very easy to optimise our schema with appropriate indices and hypertable tuning parameters. The `point` table essentially only needs to cater to one access pattern; there are scant few edge cases to worry about.

### Aggregation and Rate Conversion

The best way to understand these is probably to just read the code. Check out [IAggregator](../blob/main/ReadApi/Aggregator.cs) and [IRateConverter](../blob/main/ReadApi/Utils/RateConversion.cs).
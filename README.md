SELECT COUNT(*)
FROM public.green_taxi_trip
WHERE lpep_pickup_datetime >= '2025-11-01'
  AND lpep_pickup_datetime < '2025-12-01'
  AND trip_distance <= 1;

select * from  public.green_taxi_trip;
select * from  public.zones;

select 
date(lpep_pickup_datetime) pickup_daymax, 
max(trip_distance) max_trip_distance
from  public.green_taxi_trip
where trip_distance < 100
group by pickup_daymax
order by max_trip_distance DESC
limit 1;


SELECT 
    z."Zone" AS pickup_zone, 
    SUM(g.total_amount) AS total_amount
FROM public.green_taxi_trip g
JOIN zones z 
  ON g."PULocationID" = z."LocationID"
WHERE DATE(g.lpep_pickup_datetime) = '2025-11-18'
GROUP BY pickup_zone
ORDER BY total_amount DESC
LIMIT 1;


SELECT
    zdo."Zone" AS dropoff_zone,
    SUM(g.tip_amount) AS total_tip
FROM public.green_taxi_trip g
JOIN zones zpu
    ON g."PULocationID" = zpu."LocationID"
JOIN zones zdo
    ON g."DOLocationID" = zdo."LocationID"
WHERE zpu."Zone" = 'East Harlem North'
  AND g.lpep_pickup_datetime >= '2025-11-01'
  AND g.lpep_pickup_datetime <  '2025-12-01'
GROUP BY dropoff_zone
ORDER BY total_tip DESC;

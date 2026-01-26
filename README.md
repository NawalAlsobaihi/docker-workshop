# docker-workshop
workshop Codespaces


# Q1
docker run --rm python:3.13 pip --version


# Q3
SELECT COUNT(*)
FROM trips
WHERE trip_distance <= 1
AND tpep_pickup_datetime >= '2025-11-01'
AND tpep_pickup_datetime < '2025-12-01';

# Q4
SELECT
    DATE(tpep_pickup_datetime) AS pickup_day,
    MAX(trip_distance) AS max_distance
FROM trips
WHERE trip_distance < 100
GROUP BY pickup_day
ORDER BY max_distance DESC


# Q5
SELECT
    z."Zone",
    SUM(t.total_amount) AS total_sum
FROM trips t
JOIN zones z
  ON t.PULocationID = z."LocationID"
WHERE DATE(t.tpep_pickup_datetime) = '2025-11-18'
GROUP BY z."Zone"
ORDER BY total_sum DESC

# Q6
SELECT
    z2."Zone" AS dropoff_zone,
    SUM(t.tip_amount) AS total_tips
FROM trips t
JOIN zones z1
  ON t.PULocationID = z1."LocationID"
JOIN zones z2
  ON t.DOLocationID = z2."LocationID"
WHERE z1."Zone" = 'East Harlem North'
AND t.tpep_pickup_datetime >= '2025-11-01'
AND t.tpep_pickup_datetime < '2025-12-01'
GROUP BY z2."Zone"
ORDER BY total_tips DESC




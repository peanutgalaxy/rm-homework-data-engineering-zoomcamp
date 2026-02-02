# rm-homework-data-engineering-zoomcamp

# Module 1 Homework: Docker & SQL

## Question 1
version of pip: **25.3**

Commands used:
``` bash

1. docker run -it --rm --entrypoint bash python:3.13
2. pip --version
```


## Question 2
postgres:5432


## Question 3
**8,007**

```
select 
	sum(1)
	from green_tripdata
	where lpep_pickup_datetime >= '2025-11-01' and lpep_pickup_datetime < '2025-12-01'
	and trip_distance <= 1;
```

## Question 4
**2025-11-14**

```
select 
	lpep_pickup_datetime
	from green_tripdata
	where 1=1
	and trip_distance < 100
	order by trip_distance desc
	limit 1;
```

## Question 5
**East Harlem North**

```
select 
	sum(total_amount) as max_total_amount, 
	z."Zone"
from green_tripdata as gt
join zones as z on gt."PULocationID" = z."LocationID"
where date_trunc('day', gt.lpep_pickup_datetime) = '2025-11-18'
group by z."Zone"
order by max_total_amount desc
limit 1;
```

## Question 6
**Yorkville West**

```
select 
zdo."Zone"
from green_tripdata as gt
join zones as zpu on gt."PULocationID" = zpu."LocationID"
join zones as zdo on gt."DOLocationID" = zdo."LocationID"
where date_trunc('month', gt.lpep_pickup_datetime) = '2025-11-01'
and zpu."Zone" = 'East Harlem North'
order by tip_amount desc
limit 1
;
```

## Question 7
**terraform init, terraform apply -auto-approve, terraform destroy**


# Module 2 Homework: Workflow & Orchestration
The script for the task is on the way 
rm-homework-data-engineering-zoomcamp\2_Workflow_Orchectration\homework_kestra_etl_taxi.yaml"

## Question 1

**128.3 MiB**

## Question 2
**green_tripdata_2020-04.csv**

## Question 3
**24,648,499**

## Question 4
**1,734,051**

## Question 5
**1,925,152**


## Question 6
**Add a timezone property set to America/New_York in the Schedule trigger configuration**

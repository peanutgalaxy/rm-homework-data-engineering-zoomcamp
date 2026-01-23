
# bash command:

# for servers:
 docker-compose up -d

# for load_data.py script (load table zones)
 uv run jupyter notebook

# for image:
 docker run -it \
 --network=pipeline_default \
   taxi_ingest:v001 \
   --pg-user=root \
   --pg-pass=root \
   --pg-host=pgdatabase \
   --pg-port=5432 \
   --pg-db=ny_taxi \
   --target-table=yellow_taxi_trips
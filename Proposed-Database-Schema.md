# Job Table

|Column Name   |Typescript Type   |PostgreSQL Type   |
|---|---|---|
|id|number   |bigint   |
|job_title   |string   |character varying(256)   |
|link   |string   |text   |
|description|string   |text   |
|city   |string   |character varying(256)   |
|state   |string   |character varying(256)   |
|country   |string   |character varying(256)   |
|latitude   |number   |double precision   |
|longitude   |number   |double precision   |
|company_name|string   |character varying(256)   |
|salary_min  |number   |integer   |
|start_date  |Date   |date   |
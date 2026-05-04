# goit-rdb-fp
goit-rdb-fp

**1.**
CREATE SCHEMA IF NOT EXISTS pandemic;
USE pandemic;

**2.**
create table country
(
  id int auto_increment primary key,
  entity varchar(35) not null,
  code varchar(8) not null
);
insert into country (entity, code)
select distinct entity, code from infectious_cases;

create table infectious_cases_normalized
like infectious_cases;

alter table infectious_cases_normalized
add column country_id int first,
drop column entity,
drop column code;

alter table infectious_cases_normalized
add constraint infectious_cases_normalized_country_fk
foreign key (country_id) references country (id);

insert into infectious_cases_normalized
(`country_id`,
`Year`,
`Number_yaws`,
`polio_cases`,
`cases_guinea_worm`,
`Number_rabies`,
`Number_malaria`,
`Number_hiv`,
`Number_tuberculosis`,
`Number_smallpox`,
`Number_cholera_cases`)
(select
`id`,
`Year`,
`Number_yaws`,
`polio_cases`,
`cases_guinea_worm`,
`Number_rabies`,
`Number_malaria`,
`Number_hiv`,
`Number_tuberculosis`,
`Number_smallpox`,
`Number_cholera_cases`
from infectious_cases
inner join country on infectious_cases.entity = country.entity and infectious_cases.code = country.code);

SELECT COUNT(*) FROM infectious_cases

**3.**
select
  country.entity,
  country.code,
  avg(cast(infectious_cases.Number_rabies as unsigned)) as avg_rabies,
  min(cast(infectious_cases.Number_rabies as unsigned)) as min_rabies,
  max(cast(infectious_cases.Number_rabies as unsigned)) as max_rabies,
  sum(cast(infectious_cases.Number_rabies as unsigned)) as sum_rabies
from
  infectious_cases
inner join
  country
on
  infectious_cases.entity = country.entity
  and infectious_cases.code = country.code
where
  infectious_cases.Number_rabies != ''
group by
  country.entity,
  country.code
order by
  avg_rabies desc
limit 10;

**4.**
SELECT
`Year`,
  STR_TO_DATE(CONCAT(`Year`,'-01-01'), '%Y-%m-%d') AS first_january_year,
  CURDATE() AS `current_date`,
  TIMESTAMPDIFF(YEAR, STR_TO_DATE(CONCAT(`Year`, '-01-01'), '%Y-%m-%d'), CURDATE())
AS year_difference
FROM
  infectious_cases;

**5.**
DELIMITER //

CREATE FUNCTION CalculateDiseaseCountPerPeriod(total_cases_per_year INT, divisor INT)
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
  DECLARE average_cases DECIMAL(10,2);

  -- Check if total_cases_per_year is numeric
  IF total_cases_per_year != '' AND total_cases_per_year + 0 = total_cases_per_year THEN
    -- Calculate average cases per period
    SET average_cases = total_cases_per_year / divisor;
  ELSE
    -- Return NULL if total_cases_per_year is not numeric or empty
    SET average_cases = NULL;
  END IF;
  RETURN average_cases;
END //

DELIMITER;

SELECT
Year,
  CalculateDiseaseCountPerPeriod(Number_malaria, 12) AS average_cases_per_month,
  CalculateDiseaseCountPerPeriod(Number_malaria, 4) AS average_cases_per_quarter,
  CalculateDiseaseCountPerPeriod(Number_malaria, 2) AS average_cases_per_half_year
FROM
  infectious_cases
WHERE
  Number_malaria != '' AND Number_malaria + 0 = Number_malaria;

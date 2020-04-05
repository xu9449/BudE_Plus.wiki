  
Website idea:
To help adopter easily adopt a pet with imersive experience.
  
Logic   

Main Page:  
Location based,   
  
  
 

# SQL:

## Adopter:
``id                BIGSERIAL NOT NULL,  ``
``name              VARCHAR(30) not null unique,  ``
``password          VARCHAR(64),  ``
``tel               VARCHAR(40),  ``
``email             VARCHAR(50),  ``
``location          VARCHAR(100),  ``
``description       VARCHAR(512),  ``
``secret_key        VARCHAR(512),  ``
``first_name        VARCHAR(30),  ``
``last_name         VARCHAR(30),  ``
``adopt_date        TIMESTAMP,  ``
``pet_id            BIGINT``  
(favorite pets list)
## Shelter:  
`id                BIGSERIAL NOT NULL,`
    `name              VARCHAR(30) not null unique,`
    `tel               VARCHAR(150),`
    `email             VARCHAR(50),`
    `location          VARCHAR(100),`
    `description       VARCHAR(512),`
    `principle         VARCHAR(50)`

## Pet:    
`id                BIGSERIAL NOT NULL,`
`name              VARCHAR(30) not null unique,`
`sex               VARCHAR (10),`
`age               VARCHAR(30),`
`breed             VARCHAR(50),`
`description       VARCHAR(512),`
`adoptable         BOOLEAN not null default TRUE,`
`shelter_id        BIGINT`  
  
(Breed,


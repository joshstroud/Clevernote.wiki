## Users

| Column Name     	| Data Type 	| Details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| username        	| string    	| not null, indexed, unique 	|
| email           	| string    	| not null, indexed, unique 	|
| password_digest 	| string    	| not null 	                |
| session_token   	| string    	| not null, indexed, unique     |
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|

## Notes

| Column Name 	| Data Type 	| Details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| title       	| string    	| not null              	        |
| body        	| text    	|                                	|
| author_id   	| integer   	| not null, indexed, foreign key 	|
| notebook_id 	| integer   	| not null, indexed, foreign key 	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|

## Notebooks

| Column Name 	| Data Type 	| Details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| title       	| string    	| not null                       	|
| owner_id    	| integer   	| not null, indexed, foreign key 	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|

## Tags

| Column Name 	| Data Type 	| Details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| name        	| string    	| not null              	|
| created_at  	| datetime  	| not null              	|
| updated_at  	| datetime  	| not null              	|

## Taggings

Joins table between tags and notes

| Column Name 	| Data Type 	| Details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| tag_name    	| integer   	| not null, indexed, foreign key 	|
| note_id     	| integer   	| not null, indexed, foreign key 	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|
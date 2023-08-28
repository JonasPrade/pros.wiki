# HowTo

## Manipulate Geodata and DB

### Add new project
There are different possibilities to add projects:
- use the import_new_project_content.py script to import scripts from a prepared excel

To add a new project manual
1. create the new project_congtent in the db
2. add the project_content to a project_group
3. connect lines and project
4. connect stations and project
5. calculate geojson and centroid (calc_geojson_projects.py)


### Change railway station or railway line to ProjectContent
- correct the data in the database
- use the script calc_geojson_projects.by to recalculate the geojson and the centroid
(geojson and centroid are saved in the db -> faster API)



# Catalina Arches implementation


Catalina is based of a standard implementation of Arches 8 using the HERs standards/ data Models


## Arches Documentation


- [Arches Stable Documentation](https://arches.readthedocs.io/en/stable/)


## Models implemented
- Activity
- Application Area
- Archive Source
- Area
- Artefact
- Bibliographic Source
- Consultation
- Digital Object
- Heritage Story
- Historic Aircraft
- Historic Landscape Characterization
- Maritime Vessel
- Monument
- Organization
- Period
- Person
- Place

## CODOC CRM 
- CRMarchaeo_v1.4.rdfs.xml
	
- CRMdig_v3.2.1.rdfs.xml
	
- CRMgeo_v1.2.rdfs.xml
	
- CRMinf_v0.7.rdfs.xml
	
- CRMsci_v1.2.3.rdfs.xml
	
- arches_crm_enhancements.xml
		
- cidoc_crm_v6.2.xml

- ontology_config.json

### Installation


Arches HER Demo.


You can add the arches example into your project in a few easy steps


1. Install if from this repo (or clone this repo and pip install it locally).
```
pip install git+https://github.com/flaxandteal/arches-her-app.git
```


2. Add `"arches_her"` to the INSTALLED_APPS setting in the demo project's settings.py file below the demo project:
```
INSTALLED_APPS = [
   ...
   "demo",
   "arches_her",
]
```


3. Version your dependency on `"arches_her"` in `pyproject.toml`:
```
dependencies = [
   "arches>=8.1.0a0",
   "arches_her @ git+https://github.com/flaxandteal/arches-her-app",
]
```


4. From your project run the load package command for the app to add the model data:
```
python manage.py packages -o load_package -a arches_her
```


5. Next be sure to rebuild your project's frontend to include the plugin:
```
npm run build_development
```

## Next Steps
- Investage best way forward regarding translating Maori in Arches (WIP)
- Get info on how the client wants the read only site to be implemented, wheter its in Arches or Starches
- Deployment/ infra needs Ironed out

## More Information/ other relevant Documentation


- [Arches HERs](https://www.archesproject.org/arches-for-hers/)
- [Arches HERs user guide](https://rise.articulate.com/share/wQHshCpU3RdpQ3Q4bbHttf-_rmNej0-W#/)



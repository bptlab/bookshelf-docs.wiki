The project setup consists of 8 components:
* [Gryphon Modeler](https://github.com/bptlab/gryphon)
* [Chimera Case Execution Engine](https://github.com/bptlab/chimera)
* [Unicorn Event Processing System](https://github.com/bptlab/unicorn)
* nginx Reverse Proxy
* [Bookshelf Frontend](https://github.com/bptlab/bookshelf-frontend)
* [Goodstag PaaS](hpi.goodstag.com)
* Goodstag UHF Scanner
* [Goodberry (LCD, NFC Scanner)](https://github.com/bptlab/goodberry)

### Goodstag
> TODO
1. Plug in the UHF scanning device. It should register on the Goodstag platform automatically.

### Deployment of BPT Systems
1. Use [bpt-docker-zoo](https://github.com/bptlab/bpt-docker-zoo) for this. Fill out all required environment variables. Then `docker-compose up -d`.
1. The [Bookshelf Frontend](https://github.com/bptlab/bookshelf-frontend) has its own *docker-compose environment*. To deploy, fill out all required environment variables in `api.env`. You may have to create a Google API account for this. Fetch the information about the scenario ID and casestart ID from the Chimera API.  
1. To setup the Goodberry, follow the instruction in the [repository](https://github.com/bptlab/goodberry)

It is recommended to run all systems in a local network for demonstrations.
### Credit Score System

This doc is describing functionalities of Credit Score System created in:
* [Backend](https://github.com/wrybakiewicz/credit-score-backend)
* [Frontend](https://github.com/wrybakiewicz/credit-score-frontend)

This app calculates credit score for provided ethereum address based on multiple indicators collected from on-chain activity of the address. Each indicator has it's own wage and details - which are presended in detail on frontend. Every score - main and all of subscores are is in range of 0-1000.

### Implemented indicators:
* Address Lifetime - measures lifespan of address based on first executed transaction. Addresses older than 365 days gets 1000

### Further ideas:

### Deployment:
App is deployed on AWS using Amplify for frontend and Elastic Beanstalk for backend.

### Integrations:

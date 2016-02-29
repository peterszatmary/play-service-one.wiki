# Service One

...

## Usage

is used as microservice in ... TODO ... project.

You can use this project also standalone or with other two

- play-service-backend
- play-main-microservice-arch


GET        /calculation/big          @controllers.Application.doBigCalculation()
GET        /calculation/small        @controllers.Application.doSmallCalculation()
GET        /showRunProperties        @controllers.Application.showRunProperties()


you can try with curl or also just in browser.

images here .... TODO ....


## Deployment

./activator stage

or with other projects

./activator stage -Dhttp.port=9001

or in development mode

./activator run

or with other projects

./activator run -Dhttp.port=9001




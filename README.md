# Simulation of 4 grpc services

This simulation makes use of the next entities:
- Trevor grpc server and rabbitmq consumer
- Franklin grpc server and rabbitmq consumer
- Lester grpc server and rabbitmq producer
- Michael grpc client

## Flow

### Phase 1: Offer

- Michael will ask Lester for a heist offer, this offer is in "./lester/ofertas_grandes.csv" file.

- Michael will reject any offer that doesnt have all required values: botin_inicial, prob_exito_franklin, prob_exito_trevor, riesgo_policial

- Michael will also reject any offer that doesn't meet the next requirements:
    - At least one probability (prob_exito_trevor or prob_exito_franklin) is higer than 50%.
    - The police risk (riesgo_policial) is higher than 20%.

- If Michael rejects 3 offers in a row, Lester will make him wait 10 seconds before sending a new offer.

- Once Michael accepts an offer, he will let Lester know and start the next phase.

### Phase 2: Distraction

- Michael instructs to whoever has the highest success chance, be it Trevor or Franklin to run the distraction.

- At half point of the distraction Franklin or Trevor have a 10% chance of failing the mission.

- If they succeed, they will tell Michael.

- Once Michael gets confirmation of success, he will start the next phase.

### Phase 3: The hit

- The person that didn't run the distraction is now in charge of excuting this operation

- Now Lester acts like a notificator, telling the current star number in the mission.

- Franklin or Lester will periodically check their current star number to see if they have reached the limit.

- Once succeeded they will stop receiving their notifications and tell Michael they succeeded.

- Michael confirms the success and tells Lester to stop the notifications.

- Michael starts the last phase.

### Phase 4: Split the loot

- Michael asks for the loot from whoever excecuted the hit.

- They will split the money equally and any remnant that could not be divided will be given to Lester.

- Lester, Trevor and Franklin confirm the money received (be it less than or the exact expected amount)

- Michael makes a report (Reporte.txt) of the heist.

- Michael stops handling the operation while Trevor, Franklin and Lester wait for another heist to start.

## Considerations

- If any phase fails, Michael will create a report of the failure.

## Instructions:

### Setup rabbitmq

1. Run the rabbitmq docker container: ```docker run -d -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:4-management```
2. Exec the rabbitmq bash: ```docker exec -it rabbitmq bash```
3. Create a new user from the rabbitmq bash: ```rabbitmqctl add_user admin admin```
4. Set the new user as an administrator: ```rabbitmqctl set_user_tags admin administrator```

### Running the grpc servers

1. Run the lester container: ```make docker-run-lester```
2. Run the trevor container: ```make docker-run-trevor```
3. Run the franklin container: ```make docker-run-franklin```

### Running the grpc client

1. Run the michael container: ```make docker-run-michael```


## Tech Stack

- Protobuf
- Go
- RabbitMQ
- Docker

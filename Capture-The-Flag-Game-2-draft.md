__The game described on this page is only a proposal, and it is also outdated. No promises.__

After [Capture The Flag 1](https://github.com/isysd/swagxample/wiki/Capture-The-Flag) is complete, a follow up game may further explore the Deginner server framework. Currently, this consists of:

| Project | Description | Link |
|---------|-------------|--------|
|flask-bitjws|[Flask](http://flask.pocoo.org/) extension for [bitjws](https://github.com/deginner/bitjws) authentication.|[github](https://github.com/deginner/flask-bitjws)|
|SQLAlchemy|SQL Database client and ORM. |[website](http://sqlalchemy.org/)|
|sqlalchemy-login-models|User related data models for a server using SQLAlchemy, and json schemas. |[github](https://github.com/deginner/sqlalchemy-login-models)|

In this game of capture the flag, we will create a coin with real [bitcoins](http://bitcoin.com/) attached to it. The bitcoins will be in the form of a WIF private key stored in the `metal` key of a coin, which will serve as the flag.

```json
{
  "mint": "bitcoin",
  "metal": "privatekeyWIF",
  "userkey_id": 1
}
```

The owner of userkey_id 1 will known only by the game organizers. Participants will have open access to all source code for the server, as well as an [example Python client](https://github.com/deginner/bravado-bitjws).

The rules of the competition will be as follows:

1. Use any means of attack including the app hosting. The app will be hosted on a mock-production platform and both the code and hosting are fair game.
2. Contestants must publish the details of their attack online, preferably as an issue on the relevant github repository.

Prizes:

* Side-competition with bitcoin prize for unmasking the API server's IP address (it will be behind a proxy)
* Flag coin with bitcoin private key WIF in database, just like in the first competition.
* Second "flag" in the form of a bitcoin private key WIF stored in another directory on the API server. Contestant will have to penetrate to the file system of the server to retrieve this prize.


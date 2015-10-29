__The game described on this page is only a proposal. No promises.__

Now that [flask-bitjws](https://github.com/deginner/flask-bitjws) is free of known security issues, it is ready for pen testing. This [swagxample](https://github.com/isysd/swagxample) application is perfect, as it demonstrates how to protect a valuable secret (a coin) from theft.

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

1. Use any means of attack except against the app hosting. The app will be hosted on a free/cheap platform (probably [heroku](http://heroku.com/)) and it is the code that is the focus of the game, not deployment.
2. Contestants must publish the details of their attack online, preferably as an issue on the relevant github repository.
3. While additional issue reports are appreciated, the organizers have a limited budget and cannot promise any monetary rewards beyond the bitcoins attached to the "flag" coin.


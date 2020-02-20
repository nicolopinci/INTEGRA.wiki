The soccer dataset, once parsed, is a represented as a quadridimensional matrix. Let `inData` be this matrix. Then:

* `inData[t]` represents the positions of all the players at a given timestamp t
* `inData[t][team]` represents the positions of the player of one of the teams at a given timestamp t (`team` can be 0 or 1)
* `inData[t][team][player]` represents the position of a player of the selected team at a given timestamp t
* `inData[t][team][player][axis]` represents the x position (`axis = 0`) or the y position (`axis = 1`) of a player of the selected team at a given timestamp t

For instance, `inData[100][0][6][0]` represents the x position of the sixth player of the first team at the timestamp 100.
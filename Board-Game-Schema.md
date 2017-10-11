My [Board Game Schema](https://github.com/Barnato/Hello-world/blob/master/Board%20Game%20Schema) was based on the [Database Model For Simple Board Games](http://www.vertabelo.com/blog/technical-articles/a-database-model-for-simple-board-games) by [Vertabelo](http://www.vertabelo.com/)

I made some small changes including adding an **Invitation** table and a **Message** table. The **Invitation** table is to record invitations sent from a would be participant to a would be opponent. This would be an essential step before a new game could be created by the game server. 

The **Message** table would allow players to message each other. 

The **Result** table in the Vetabelo data model also become the **Game** table in my schema and an additional table was added called the **Status** table. This is because I wanted to separate the recording of the result (e.g. score) from the recording of the winner identity and loser identity. 
# Class objects

The game service  
The Arena (_ar) that the panel is play on .  
gameClient.util.Range2Range _w2f adjust the graph to the panel size.  
Graphics2D g2D;  
the Images agent ,pokemon,background, info, remote the panel draw.

**

# function's class

1. **Regular constructor**

2. **updatapanel-** sat the size of the panel and updata in w2f.

3. **paint-** First draw the background of the game according to the appropriate size and then the graph with the agents and Pokemon.

4. **drawPokemons-** draws the pokemons.  
Takes the Pokemon list from the arena and goes over it and creates the Pokemon on the graph by position.

5. **drawGraph-** draws the graph. 
Takes the graph from the arena and goes over the vertices and nodes. And sends to a function that draws the vertex and draws the egeds.

6. **drawEdge-** draws the edges.
The function maintains the side according to the source and destination geo location it draw a line using the JPanel function drawLine.

7. **drawNode-** draws the nodes.  
Uses the geoLocation of the nodes in the graph and the fillOval function , fillOveal and setColor of the JPanel.

8. **drawAgants-** draws the agants.  
Takes the Agants list from the arena and goes over it and creates the Agant on the graph by position.

9. **drawInfo-** draws the info.  
draws the agent's scores and the time left.

**
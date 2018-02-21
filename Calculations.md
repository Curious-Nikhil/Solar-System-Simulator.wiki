# To Calculate Planeatary Positons
![flowchart](https://image.ibb.co/bNeu3H/Solar_System_Sim_V_4_5.png)
## Sources
* [Positions of the Sun and the Planets](https://aa.quae.nl/en/reken/hemelpositie.html)
* [How to Make](https://aa.quae.nl/en/reken/hemelpositie.html)
* [Solving Kepler's Equation](http://www.jgiesen.de/kepler/kepler.html)
* [Expansion Series](http://www.jgiesen.de/kepler/kepler1.html)
* [Expansion Series - Explanation](http://www.stargazing.net/kepler/kepler.html#twig03)
* [Date Calculation Algorithm](https://alcor.concordia.ca//~gpkatch/gdate-algorithm.html)
* [Calcualte duration between dates](https://www.timeanddate.com/date/durationresult.html?d1=01&m1=4&y1=2017&d2=26&m2=4&y2=2017)
* [Ephemeris](http://www.stargazing.net/kepler/ellipse.html)
* [Planatery Orbits](http://nbodyphysics.com/blog/2016/05/29/planetary-orbits-in-javascript/)

### Step 1 - Avg n

<img src="https://latex.codecogs.com/svg.latex?n&space;=&space;\frac{0.9856076686}{a^{3/2}}" title="n = \frac{0.9856076686}{a^{3/2}}" />

### Step 2 - Mean Anomaly

![](https://image.ibb.co/fKkWXc/image.png)

### Step 3 - True Anomaly

**Credits** [www.jgiesen.de](http://www.jgiesen.de/kepler/kepler.html)


### Step 4 - Orbit Radius

![](https://image.ibb.co/ns6S5x/image.png)
### Step 5 - Heliocentric Coordinates


***

# Hohmann's Transfer Orbit
![](http://planetary.s3.amazonaws.com/assets/images/charts-diagrams/20131122_hohmann_transfer.gif)


A Hohmann transfer orbit can take a spacecraft from Earth to Mars. The orbit is an elliptical one, where the periapsis is at Earth's distance from the Sun and the apoapsis is at Mars' distance from the Sun. The transfer orbit has to be timed so that when the spacecraft departs Earth, it will arrive at its orbit apoapsis when Mars is at the same position in its orbit. Earth and Mars align properly for a Hohmann transfer once every 26 months.

### Sources
- [Instructables](http://www.instructables.com/id/Calculating-a-Hohmann-Transfer/)
 - [Postion of Homann Transfer](https://space.stackexchange.com/questions/4406/hohmann-transfer-equation-of-motion)
 - [Hohmanns Transfer Orbit Complete](http://jwilson.coe.uga.edu/EMAT6680Fa05/Bacon/hohmanntransfers.html)
 - 
### Step - 

### Step 5 - Calculate Position
<img src="https://latex.codecogs.com/svg.latex?x=a\left(\cos\tau-e\right)" title="x=a\left(\cos\tau-e\right)" />

<img src="https://latex.codecogs.com/svg.latex?y=a\sqrt{1-e^2}\sin\tau" title="y=a\sqrt{1-e^2}\sin\tau" />

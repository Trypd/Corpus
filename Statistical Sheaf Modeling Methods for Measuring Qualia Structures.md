# Statistical Sheaf Modeling Methods for Measuring Qualia Structures 

Donna A. Dietz Michael Robinson 

November 3, 2026 

#### **Abstract** 

Mathematical _sheaves_ are an abstraction that captures the notion that consistency between local properties can lead to a global picture. There are a number of (mathematical) phenomena that sheaves exhibit, which seem tantalizingly close to what one might hope a theory of qualia would explain. Recently, the theory and abstraction of sheaves has been transformed into robust computational tools for understanding complex systems. These tools are now ripe to help qualia researchers forge robust and testable models. Intuitively, as conscious entities, rather than experiencing “everything all at once,” our experience is coherent to varying degrees. Sheaves can model this rather nicely. This chapter presents the practical and theoretical considerations of sheaves in data modeling, with a view towards computational models that can support statistical hypothesis testing. 

## **Contents** 

|**1**|**Introduction**|**2**|
|---|---|---|
|**2**|**A worked example: least squares regression**|**3**|
|**3**|**State and sense data**|**6**|
|**4**|**Useful structures within graphs**|**10**|
|**5**|**Topology: Locality of data**|**14**|
|**6**|**Sheaves: Stating a local-to-global hypothesis**|**18**|
|**7**|**Consistency: Inferences from observations**|**26**|
||7.1<br>Perfect consistency: sections of a sheaf . . . . . . . .|. . . .<br>26|
||7.2<br>Handling approximation with pseudometrics . . . . .|. . . .<br>31|
||7.3<br>Relaxing consistency under uncertainty<br>. . . . . . .|. . . .<br>33|
|**8**|**Testing consistency as a hypothesis**|**36**|



1 

|**9**|**Fut**|**ure directions**|**39**|
|---|---|---|---|
||9.1|Multiple sub-hypotheses . . . . . . . . . . . .|. . . . . . . .<br>39|
||9.2|Building informative null models . . . . . . .|. . . . . . . .<br>41|
|**10 **|**Con**|**clusion**|**41**|



## **1 Introduction** 

Formalizing a problem carefully provides a handhold for modeling, by identifying which comparisons between variables are admissible. This chapter shows that we can encode admissible comparisons as mathematical _sheaves_ , and then derive practical solutions to problems by building successively more structured consistency checks, to measure, localize, and interpret the extent of consistency within a model with respect to observations. 

A model should be internally coherent before it can be tested against data. As this chapter proceeds, we will successively strengthen what we mean by coherence. We start with assessing structural consistency among model components, then functional consistency between model state information, and finally statistical consistency between observations as mediated by the model. Each step imposes additional constraints, against which we gain inferential leverage. The weakest consistency checks can be encoded as elementary mathematical structures that are likely familiar to the reader already, such as _directed graphs_ . Stronger consistency checks require increasingly sophisticated mathematical objects, such as _sheaves of pseudometric spaces_ and the _assignment distribution_ . Table 1 summarizes the key definitions that achieve this progression. 

When we build models by diagramming the dependencies between variables, we reveal how complex hypotheses are assembled, and how they must be tested against observational data. The unifying theme is that _spans_ —where several observable variables are predicted from a latent variable—build complex hypotheses. On the other hand, _cospans_ — where distinct variables all predict a common variable—test hypotheses. Together, spans and cospans describe the architecture of hypothesis construction and testing, which the chapter expands into a systematic and practical framework for modeling. Those spans and cospans that are relevant to a problem are captured in its _topology_ . The admissible values and functional relationships between variables are representable by a _sheaf_ on this topology. 

The goal of this chapter is to show how these successive notions of consistency culminate in a practical statistical framework, in which modeldata agreement is quantified by consistency radius and evaluated through hypothesis testing. 

Although this chapter includes many small examples to explain the concepts involved, we will introduce the example of _binocular rivalry_ [3, 11, 9], and carry it through the chapter as a sequence of successively richer examples. These examples follow the tower of modeling constraints outlined in Table 1, 

2 

Table 1: Tower of consistency checks of increasing inferential <u>power</u> 

|Concept|Ref.|Consistency check on...|
|---|---|---|
|Directed graph|Def. 1|Dependency assumptions|
|Topology|Def. 6|Locality assumptions|
|Sheaf|Def. 7|Functional relationships|
|Section|Def. 9|Agreement between observations|
|Continuity|Def. 10|Quantitative stability of predictions|
|Consistency radius|Def. 11|Observational fit to model|
|_p_-value|Def. 12|Statistical plausibility|



- **Directed graph** (Example 1) Shows the relationship between image sense data from the two eyes and the overlap region between them, 

- **Topology** (Example 8) Adds a unified latent scene “in the brain” or “in the world,” 

- **Sheaf** (Examples 13 and 14) Adds the response to light from each receptor in the retina and the functional relationships between them, 

- **Section** (Example 16) Infers a unified scene from both eyes if they agree about the scene, 

- **Continuity** (Example 18) Requires that similar images in the retina should correspond to similar unified latent images and similar overlap images, 

- **Consistency radius** (Example 20) Measures how different the two images are from each other by way of comparing them with the unified and overlap images, and finally 

- _p_ **-value** (Example 22) Detects when the differences between the images are unlikely to have arisen from a single scene. When the _p_ -value is low, it is unlikely that the observations from each eye could have arisen from a single scene. 

In this way, the tower of increasingly stringent consistency checks provides for more complete models, from which stronger inferences can be drawn. 

## **2 A worked example: least squares regression** 

Before building the tower of consistency checks with mathematical formality, let us show how diagrammatic modeling works informally first. Suppose we wish to find the best fit line _L_ for four points, _A_ , _B_ , _C_ , _D_ , where 

and 



<!-- Start of picture text -->
A  = (0 , yA ) ,<br>B = (1 . 5 , yB ) ,<br>C = (1 . 5 , yC ) ,<br>D = (3 , yD ) .<br><!-- End of picture text -->



<!-- Start of picture text -->
3<br><!-- End of picture text -->

By a best fit line _L_ , we seek two numerical values, for the slope _m_ and intercept _b_ , such that the equation of the line 



<!-- Start of picture text -->
y =  mx  +  b (1)<br><!-- End of picture text -->

best approximates the _y_ value for each point, when given its _x_ value. For instance, if we consider the point _B_ , which has _x_ = 1 _._ 5, we would aim to have 



<!-- Start of picture text -->
yB ≈ 1 . 5 m  +  b.<br><!-- End of picture text -->

Put a little more precisely, we would like the quantity 



<!-- Start of picture text -->
|yB − (1 . 5 m  +  b ) |<br><!-- End of picture text -->

to be as small as possible. 

Before we attack the problem directly, the perspective advocated in this chapter is that we should consider the variables in play and the dependencies between them. For instance, it is natural to suppose that there is an _X_ variable and a _Y_ variable, and that _Y_ depends on _X_ according to Equation (1). We might draw a picture of that relationship with an arrow 

#### _X Y_ 

This idea is a good one and leads rather directly to _causal modeling_ [12]. On the other hand, since the relationship between _X_ and _Y_ is somewhat “buried in the arrow”, this chapter takes a complementary perspective that unpacks the relationship somewhat more explicitly. 

To that end, we suppose that there is a hidden “latent model” expressed by Equation (1) that governs each of the data points we have observed. So instead of separating the _X_ and _Y_ variables, think of each point _A_ , _B_ , _C_ , and _D_ as a single observation that depends on the line _L_ . We can express this idea with a _directed graph_ (Definition 1), 



<!-- Start of picture text -->
A<br>B L C<br>D<br><!-- End of picture text -->

The idea is that if we were to know the _m_ and _b_ parameters in Equation (1), we would know the line _L_ , and this information determines each of our observations. This directed graph is an example of a _span_ (Definition 5), since it expresses that observable variables are predicted from a latent variable. Each arrow starting at _L_ and pointing to a data point represents the process of collecting that data point, under the hypothesis that it “came from” the line _L_ . We call each of the _A_ , _B_ , _C_ , _D_ , and _L_ the _vertices_ of the directed graph, and each of the arrows _L → A_ , _L → B_ , _L → C_ , _L → D_ the _edges_ of the directed graph. 

We can add some more information to the vertices and edges, so that the actual values of the variables are directly computable. Let us start 

4 

by labeling each vertex with the set of possible values its corresponding variable might take. For instance, given that the line _L_ is determined by its slope _m_ and intercept _b_ , we can represent this as a point in ( _m, b_ ) _∈_ R<sup>2</sup> . On the other hand, each of the data points consisted of an _x_ value and a _y_ value. It would seem reasonable to label each data point with a point in R<sup>2</sup> as well, but it turns out that this is not quite the best choice. The _x_ values are better thought of as part of the process that generated each data point as explanatory variables, so that the _y_ values are better thought of as the response variables. As such, only _y_ values are used as labels on the data points, so they are points in R. Thus far, our relabeled graph is 



<!-- Start of picture text -->
R<br>R R 2 R<br>R<br><!-- End of picture text -->

Since we have labeled the vertices of the graph with sets, it is natural to label the edges with functions. The domain and range for the function on an edge should be what is specified by the vertices on its ends. Each of the four edges have the same domain, namely the set of ( _m, b_ ) _∈_ R<sup>2</sup> . Their ranges are also the same set, namely the set of _y ∈_ R, so to encode the idea that the line is given by Equation (1), it seems like we need to write this equation on each edge. That is correct, with one caveat: the _x_ values are “frozen in” to each edge. That is, the edge _L → A_ will use _x_ = 0, whereas the edge _L → B_ will use _x_ = 1 _._ 5. The fully labeled graph is 



<!-- Start of picture text -->
R<br>b<br>1 . 5 m + b 1 . 5 m + b<br>R R 2 R<br>3 m + b<br>R<br><!-- End of picture text -->

To express the transformation from labeling the directed graph with names of variables to sets and functions, we call this kind of graph a _sheaf diagram_ (Definition 7). 

Given the sheaf diagram, we can show the original regression problem graphically. Specifically, we know the values of each of the data points, 

5 

but not the line. 



<!-- Start of picture text -->
yA<br>b<br>1 . 5 m + b 1 . 5 m + b<br>yB ( m, b ) yC<br>3 m + b<br>yD<br><!-- End of picture text -->

This selection of values from each of the corresponding sets of possible values is called an _assignment_ (Definition 8). If we call the assignment _a_ , we can think of it as a function from the the vertices of the graph to the corresponding sets. So, for instance the assignment in the regression problem has _a_ ( _A_ ) = _yA_ . The regression problem itself then consists of finding the best choice for _a_ ( _L_ ) = ( _m, b_ ), given that we already know that 



<!-- Start of picture text -->
a ( A ) =  yA, a ( B ) =  yB, a ( C ) =  yC , a ( D ) =  yD.<br><!-- End of picture text -->

The “best choice” for _a_ ( _L_ ) = ( _m, b_ ) should be the one that yields the best approximations using Equation (1). According to classical statistics, the quality of the approximation is measured by taking the sum of squares of the errors at each data point, 



<!-- Start of picture text -->
|b − yA| 2 +  | 1 . 5 m  +  b − yB| 2 +  | 1 . 5 m  +  b − yC | 2 +  | 3 m  +  b − yD| 2 .<br><!-- End of picture text -->

This quantity is generalized substantially by the _consistency radius_ of the assignment (Definition 11). A little work shows that the minimum value of the above expression occurs when _m_ = 1, _b_ = 1. This is one of the most important points of this chapter, that _minimizing consistency radius is a general inference procedure_ . 

## **3 State and sense data** 

A _directed graph_ is a convenient representation for how a model posits that various data are related to one another. Over the course of this chapter, we will add greater definition to a model, using a directed graph as a starting point. 

The formal definition of a directed graph (below, Definition 1) posits the existence of two kinds of data: _vertices_ and _edges_ . Each vertex represents a datum, which may be an observation, a latent state, or a model parameter (we will defer discussion of types and values of data until Section 6). Each edge expresses a dependency between two data, wherein the destination datum depends upon the source datum. As such, edges “summarize” from richer data to poorer data. Additionally, edges can contain “frozen in” parameters governing the dependency. 

**Definition 1.** A _directed graph G_ = ( _V, E_ ) consists of a finite set _V_ of _vertices_ and a finite set _E ⊆ V × V_ of _edges_ . If _e_ = ( _a, b_ ) is an element of _E_ , we often write _a → b_ to express the fact that both _a_ and _b_ are vertices, and say that _e_ is an _edge from a to b_ . Moreover, _a_ is the _source of e_ , and _b_ is the _destination of b_ . 

6 

The definition of a directed graph does _not specify any details_ about the vertices or edges, since that will come later as we add more structure. However, even the limited information contained in a directed graph is sufficient to identify the presence of spans or cospans in the graph (to be defined in Section 4), which indicate a consistency tests can be performed. 

**Example 1.** (Overlapping vision) Consider binocular vision, by which we simply mean that two eyes are viewing overlapping portions of a scene. In some animals, there is a narrow overlap, and three-dimensional views may not be unambiguously derived from vision, whereas in others, a more substantial overlap can give rise to a three-dimensional view. Therefore, we do not assume immediately that the goal of binocular vision is to result in the perception of depth. 

The left and right eye independently collect scene data from the light falling on each retina, and these data are then sent to the brain for processing. If the two views of the scene from the two eyes are consistent enough, the brain can form a coherent image of the scene and can additionally infer the presence of depth in the scene. On the other hand, if the two views of the scene are not consistent, the phenomenon of _binocular rivalry_ occurs. Binocular rivalry can produce the sensation of one or the other eye’s views dominating, and sometimes the dominating view changes abruptly [9]. 

A small graph that represents the binocular rivalry problem consists of three vertices: _L_ , _R_ , and _B_ , and two edges _L → B_ and _R → B_ . _L_ represents the view from the left eye and _R_ represents the view from the right eye. _B_ represents the view in the overlap region that is seen by both eyes. The graph can be expressed conveniently by the diagram 



<!-- Start of picture text -->
L R<br>B<br><!-- End of picture text -->

The model implied by this graph asserts that the two eyes _L_ and _R_ produce sense data that gets compared (by the brain) in the overlap region _B_ . In Section 6, the edges will eventually become functional relationships. As a result, the edges _L → B_ and _R → B_ should not be thought of as _combining_ the images from the eyes, but rather summarizing the information that can be compared. 

A mathematically accurate way to think of the situation is that if we only have the view from _L_ (because the right eye is closed, perhaps), then the model asserts that this view determines _B_ . Moreover, the summary of the scene in _B could_ be seen by the right eye _R_ as well, if had been open. If observations from both eyes are available, there may be conflict between the eyes if they disagree about _B_ , resulting in no well-defined view in the overlap region. 

No less important, but still hidden in this model, is the idea of a _unified_ view of the scene formed by non-rivalrous binocular vision. This will become revealed later in Example 8. 

When considering binocular vision, the sense data produced by the eyes are fundamentally the same type—visual images. Often there are 

7 

situations where a phenomenon is best described as being _multi-modal_ , which is to say that several different types of sense data are in play. 

**Example 2.** (Hidden transmitter) A concrete case of a multi-modal scene occurs during search-and-rescue operations. A radio beacon attached to a stranded individual can be detected by various kinds of sensors that report its relative distance, signal strength, or other location data [14]. While modern GPS-enabled beacons can yield very precise location data on their own (by recording signals from multiple satellites), these data can be inaccurate. Moreover, the beacons can become dislodged, forcing rescuers to use simpler technology [7]. 

We can once again form a graph to represent the situation where a hidden transmitter’s signal is detected by several sensors, from which the location of the hidden transmitter can be deduced. One such graph is shown below, 



<!-- Start of picture text -->
S 1 S 2<br>X<br>S 3 S 4<br><!-- End of picture text -->

The location of the hidden transmitter, which is unknown to the sensors but ultimately determines their measurements, is represented by the vertex _X_ . There are four different sensors _S_ 1, _S_ 2, _S_ 3, and _S_ 4, each at different locations, and each with different capabilities: 

- _S_ 1 can measure the bearing (compass direction) to the hidden transmitter, 

- _S_ 2 can measure the signal strength of the hidden transmitter, 

- _S_ 3 can measure both the signal strength and bearing of the hidden transmitter, and 

- _S_ 4 can measure the signal strength of the hidden transmitter. 

The presence of four edges _X → Sk_ , for _k_ = 1 _, . . . ,_ 4, implies that if the hidden transmitter’s location were to be known, then we could use physical principles to predict the measurements from each of the four sensors. 

Note well that unlike the graph in the overlapping vision example (Example 1), in which the edges point “into” the vertex _B_ , in the graph in the hidden transmitter example (Example 2), the edges point “away” from the vertex _X_ . The difference between these two graph structures will play an important role in what follows. When edges point “into” a vertex, this yields an opportunity for a data consistency test, whereas when the edges point “away” from a vertex, this is an opportunity to specify a hypothesis about how data sources combine into a unified picture. These are not the only kind of structures within graphs; two more are _paths_ and _loops_ . 

**Definition 2.** In a directed graph _G_ = ( _V, E_ ), a sequence ( _v_ 1 _→ v_ 2) _,_ ( _v_ 2 _→ v_ 3) _, . . . ,_ ( _vn−_ 1 _→ vn_ ) of edges is called a _path from v_ 1 _to vn_ , which is to 

8 

say that the destination of each edge is the source of the next edge in the sequence. A path from _v_ to _v_ (starting and ending at the same vertex) is called a _loop_ . A loop consisting of a single edge _v → v_ is called a _self-loop_ . If the only loops in a directed graph are self-loops<sup>1</sup> , the graph is said to be _acyclic_ . 

Since edges express dependency, the presence of a loop expresses a feedback relationship between several different data. If _a_ and _b_ are both part of the same loop, then the model expresses that both _a_ depends on _b_ , and _b_ depends on _a_ . This _feedback_ relationship is entirely possible, especially if data consist of timeseries and the dependency contains a time lag, for instance. 

On the other hand if the dependency conditions are to be interpreted as being instantaneous, acyclicity is a consistency check on the model represented by a directed graph. While it is not impossible or undesirable for a model to contain loops, models described by acyclic directed graphs are easier to analyze. 

The previous examples showed that small graphs can be useful for identifying structure in problems. The graph for a given problem can become quite large, as Example 3 shows. This is especially useful when it reveals structure that would otherwise be hidden. 

**Example 3.** (Road trip) Imagine planning a road trip along the northeastern coast of North America, starting at Halifax, Nova Scotia, Canada and ending at Philadelphia, Pennsylvania, USA. Although one would naturally consult a map, one might consider building a graph that summarizes the most relevant waypoints along the journey. In such a graph, the vertices are cities, and the edges are the driving routes from one city to the next. Taking inspiration from the idea that vertices should represent variables and edges are dependencies between them, we can imagine that the main consideration is the total accumulated driving time along the journey. Each edge then supplies a prediction of what the driving time between the two waypoints it connects will be. 

After consulting a map with estimated driving times, one might obtain the graph shown below (see Table 2 listing the names of the cities involved), where the edges are labeled driving time (in hours) between cities. 



<!-- Start of picture text -->
3 1 1 1 1<br>HFX BAN AUG PME PNH LOW<br>0 . 7<br>1 0 . 7<br>BOS 1 WOR<br>1 . 1<br>0 . 7<br>SCR 3 NHCT HAR 1 . 5 PRD<br>0 . 7<br>2<br>2 0 . 8<br>2 0 . 8 1<br>PHL NY C NLCT<br>1 . 7<br><!-- End of picture text -->

> 1Self loops are not required for acyclicity, but will be implied for transitive closure, to be defined later in Definition 3. 

9 

Table 2: Cities in the northeastern <u>part</u> of North America, used in Example 3 

|Abbrev.|City name|State/Province|Country|
|---|---|---|---|
|_HFX_|Halifax|Nova Scotia|Canada|
|_BAN_|Bangor|Maine|USA|
|_AUG_|Augusta|Maine|USA|
|_PME_|Portland|Maine|USA|
|_PNH_|Portsmouth|New Hampshire|USA|
|_LOW_|Lowell|Massachusetts|USA|
|_BOS_|Boston|Massachusetts|USA|
|_WOR_|Worcester|Massachusetts|USA|
|_NHCT_|New Haven|Connecticut|USA|
|_NLCT_|New London|Connecticut|USA|
|_PRD_|Providence|Rhode Island|USA|
|_PHL_|Philadelphia|Pennsylvania|USA|
|_SCR_|Scranton|Pennsylvania|USA|
|_NY C_|New York|New York|USA|



Certain features that would not be obvious from a table of distances become visible in the graph. For instance, certain cities are decision points, namely _PNH_ , _PRD_ , _NHCT_ . One must pass through each of these cities, and moreover once one has reached one of these locations, there is a choice about how to proceed. 

It is also important to recognize the difference between a path and an edge. While there is a path _HFX →· · · → PHL_ , there is no edge _HFX → PHL_ . The distinction lies in the following intuition: the presence of a path means that it is possible to start at _HFX_ and ultimately arrive at _PHL_ , whereas an edge _HFX → PHL_ would imply that one can travel _directly_ from _HFX_ to _PHL_ without making intermediate stops. Sometimes this distinction is useful, and sometimes it is not! 

## **4 Useful structures within graphs** 

The road trip example (Example 3) suggests that the distinction between a dependency expressed by an edge versus a path can be an important one. Conversely, it is useful to consider graphs in which this distinction vanishes, called _transitively closed graphs_ . 

**Definition 3.** A directed graph is said to by _transitively closed_ if whenever there is a path from _a_ to _b_ , there is also an edge _a → b_ . 

A _partially ordered set_ is a set _P_ and a relation _≤_ , which means that 

**Reflexivity** If _a ∈ P_ , then _a ≤ a_ holds. 

**Antisymmetry** If _a ≤ b_ and _b ≤ a_ both hold, then _a_ = _b_ . 

**Transitivity** If _a ≤ b_ and _b ≤ c_ both hold, then _a ≤ c_ . 

Evidently, the graphs in the overlapping vision example (Example 1) and the hidden transmitter example (Example 2) are transitively closed, 

10 

since there is no opportunity for trouble. In contrast, the graph in the road trip example (Example 3) is not transitively closed. **Corollary 1.** _Suppose that G_ = ( _V, E_ ) _is an directed acyclic graph that is also transitively closed, and every vertex is part of a self-loop. Taking the presence of an edge a → b as a relation a ≤ b between vertices makes the set of vertices V into a partially ordered set._ 

The reader is warned that drawing transitively closed graphs quickly gets visually cluttered. If we were to add all the edges to the graph in the road trip example (Example 3) needed to make it transitively closed, the structure of the decision points _PNH_ , _PRD_ , _NHCT_ would become obscured. Therefore, we will generally avoid drawing all of the edges needed to make a graph transitively closed, preferring instead to merely state that the graph in question has all necessary edges for this to be true. In this way, we make use of the fact that graphs can contain others as _subgraphs_ , which is formalized by the next definition. 

**Definition 4.** Suppose that _G_ 1 = ( _V_ 1 _, E_ 1) and _G_ 2 = ( _V_ 2 _, E_ 2) are two directed graphs, in which _V_ 1 _⊆ V_ 2 (every vertex of _G_ 1 is also vertex of _G_ 2) and _E_ 1 _⊆ E_ 2 (every edge of _G_ 1 is an edge of _G_ 2). We say that _G_ 1 is a _subgraph_ of _G_ 2. 

Studying subgraphs of specific forms is a useful way to characterize the relationships expressed in a larger graph. Two kinds of subgraphs are especially important in understanding the dependency relationships between data in a model. 

First, suppose a collection of variables _A_ 1 _, . . . , An_ all share a common source _B_ . This is expressed in a directed graph by a collection of edges _B → Ai_ , so the whole graph might look like 



<!-- Start of picture text -->
(Span) B<br>A 1 · · · An<br><!-- End of picture text -->

This kind of graph is called a _span_ . As a very small example, _B_ could be the financial bank ledger of a store, and _A_ 1, _. . ._ , _An_ could represent the records of each cash register. If we have access to the bank ledger, then this completely determines what we would expect to see in each cash register’s record as well, because the ledger should contain all of the store’s transactions in their entirety. 

We interpret a span as a building block for many hypotheses we might make about a model. If _B_ is known then we can predict all of the values of the _Ai_ from the value of _B_ . This is typically called a _forward problem_ . Conversely, if _B_ is not observable but the _Ai_ are, it is common to say that _B_ is a _latent_ variable, and the problem of finding values of _B_ given values of the _Ai_ is called an _inverse problem_ . 

If we reverse the arrows in a span, we obtain a graph that looks like 



<!-- Start of picture text -->
(Cospan) B<br>A 1 · · · An<br><!-- End of picture text -->

11 

This kind of graph is called a _cospan_ . If _A_ 1, _. . ._ , _An_ represent the addresses on each piece of mail delivered to a residence, then _B_ could represent the postal code associated to that residence. Each address should contain the postal code, and moreover, all of the mail delivered to the residence should have the same postal code. 

We can interpret a cospan as saying that all of the _Ai_ can be used to predict _B_ as a common summary. If we observe values for all of the _Ai_ , and they all predict the same value for _B_ , we say that the values are _consistent_ . What is more interesting is that if we know some—but not all—consistent values for the _Ai_ variables, then a cospan places a constraint on the possible consistent values for the remaining _Ai_ variables. This modeling behavior can be very counter-intuitive! 

In a very concrete sense, _spans build complex hypotheses; cospans test them_ . With these ideas in mind, the formal definitions of span and cospan should not be surprising. 

**Definition 5.** Suppose that _V_ = _{a, b, c}_ are three vertices of a graph. A subgraph whose edges are _{a → b, a → c}_ is called a _span_ . Dually, a subgraph whose edges are _{b → a, c → a}_ is called a _cospan_ . We call the vertex _a_ the _center_ of the span or cospan. 

We have already seen a cospan in the overlapping vision example (Example 1) and a span in the hidden transmitter example (Example 2). Moreover, the road trip example (Example 3) contains several examples of each. As the rest of the chapter will show, nearly every statistical inference problem can be viewed as alternating spans and cospans. Sometimes they naturally come in pairs, as Example 4 below shows. 

**Example 4.** (Lightning) When a lightning strike occurs nearby, the flash from the bolt arrives nearly instantaneously, but the rumble of thunder arrives some time later. The apparent separation of these two events in time is due to the fact that the speed of sound is much slower than the speed of light. If two observers at different locations with synchronous clocks experience the same lightning event, they will report the same flash time (within less than a millisecond) but potentially different thunder times, because the speed of light is much faster than the speed of sound. 

Suppose that the lightning strike location and time are represented by _X_ , and the two observers are represented by _A_ and _B_ . Both of their observations are determined by _X_ through physical laws. While they will hear the sound differently, both of the observers will agree on the flash time _T_ . This can be represented by the following directed graph, 



<!-- Start of picture text -->
X<br>A B<br>T<br><!-- End of picture text -->

This graph has a span centered on _X_ , because _X_ determines both _A_ and _B_ . It has a cospan centered on _T_ , because _A_ and _B_ should share the same 

12 

flash time _T_ . It is not expected that their records of the thunder time will be similarly comparable. Of course, if their clocks are inaccurate, they will disagree about _T_ as well. 

**Example 5.** (Regression models) A common problem in statistics is to find a simple equation that best fits a set of data points. Intuitively, fitting a line affords less freedom than fitting a curve, so what counts as a best-fit line or a best-fit curve could be different. Nevertheless, both can be tested against the data. 

Suppose we have five observations _O_ 1 = ( _x_ 1 _, y_ 1), _O_ 2 = ( _x_ 2 _, y_ 2), _O_ 3 = ( _x_ 3 _, y_ 3), _O_ 4 = ( _x_ 4 _, y_ 4), and _O_ 5 = ( _x_ 5 _, y_ 5), which correspond to points in the plane. We could imagine a curve model _Mk_ for these data points which defines a polynomial of degree _k_ , 

_y_ = _a_ 0 + _a_ 1 _x_ + _. . . akx_<sup>_k_</sup> _._ 

If we substituted _xi_ into such an equation, we will obtain a _prediction y_ � _i_ . Ideally, the predictions fit the data, which means that we hope that _y_ � _i_ = _yi_ , for _i_ = 1 _, . . . ,_ 5. 

Each model, say _M_ 1, corresponds to a single span: 



<!-- Start of picture text -->
M 1<br>O 1 O 2 O 3 O 4 O 5<br><!-- End of picture text -->

Structurally, we can express the relationships between all of the models together and the observations as a single graph, 



<!-- Start of picture text -->
M 1 M 2 M 3 M 4 · · ·<br>O 1 O 2 O 3 O 4 O 5<br><!-- End of picture text -->

Since there is a span centered at each _Mk_ in the graph, the graph expresses the fact that each model predicts all of the observations. Each model _Mk_ is a hypothesis about how the data points are placed on the plane. 

Moreover, the observations are what they are, and of course need not agree with the predictions of any of the models. This fact is expressed in the graph by the presence of a cospan centered on each observation. Briefly, each data point corresponds to a specific test we can run on the models. 

**Remark 1.** Cospans are related to—but not exactly identical to—Judea Pearl’s notion of a _collider_ in a causal diagram [12]. The most significant difference is that in this chapter (in Section 6) we promote edges in the graph to become _functional_ relationships, whereas the edges in Pearl’s causal diagrams are _conditional probability_ relationships. 

A cospan like 



<!-- Start of picture text -->
a b c<br><!-- End of picture text -->

means that both _a_ and _c individually_ determine the value of _b_ . However, in a causal diagram, the same picture implies that _a_ and _c jointly_ determine the value of _b_ . 

13 

There is a clear way to translate between these two perspectives. Specifically, the causal diagram can be systematically translated into a larger directed graph that exposes functional relationships [16], by replacing each cospan in the causal diagram with a diagram of the form 



<!-- Start of picture text -->
a a × c c<br>b<br><!-- End of picture text -->

where _a × c_ represents the set of ordered pairs and the arrows in the top row select one or the other variable. 

## **5 Topology: Locality of data** 

What is the domain of validity for different parts of a model? Given a graph of dependency relationships, there are various opportunities for building hypotheses and tests. Some of these are automatic (the graph forces them upon us), whereas others are optional (depending on how broadly applicable we wish our models to be, or how stringent we wish our tests to be). This flexibility appears concretely in whether we demand (on principle) that the graph be transitively closed. A topology removes the ambiguity about these choices. It is a consistency check on locality assumptions, from which spans and cospans—and hence hypotheses and tests—can be derived. 

**Definition 6.** Suppose _X_ is a set. A _topology_ on _X_ is a collection _T_ of subsets of _X_ , such that 

1. The empty set _∅_ is in _T_ . 

2. The set _X_ is in _T_ . 

3. _T_ is closed under arbitrary unions, which means that if _U ⊆T_ is any subcollection, then its union _∪U_ is an element of _T_ . 

4. _T_ is closed under finite intersections, which means that if _U_ and _V_ are elements of _T_ , then their intersection _U ∩ V_ is in _T_ . 

The pair ( _X, T_ ) is called a _topological space_ . Each element of _T_ is called an _open set_ of the topological space. 

**Example 6.** Let _X_ be the set _{_ 1 _,_ 3 _,_ 7 _}_ . Among several possibilities, the collection _T_ forms a topology when defined by 

_T_ = _{∅, {_ 1 _,_ 3 _}, {_ 7 _}, {_ 1 _,_ 3 _,_ 7 _}}._ 

Note that in this topology, 1 and 3 cannot be separated. 

Although stated in set-theoretic language, Definition 6 is closely related to the graph-based approach from the previous sections. If we consider the elements of a topology _T_ on a set _X_ as vertices, and the superset<sup>2</sup> 

> 2Although a subset relationship might feel more natural, and would result in a mathematically equivalent formulation, it is opposite of the standard formulation when one ultimately builds sheaves on topological spaces. 

14 

relationship _U ⊇ V_ to correspond to an edge _U → V_ , the topology corresponds to a graph. We will carry this idea forward throughout the chapter: open sets in the topology will correspond to vertices and to observations, and superset relationships correspond to edges and to dependencies. 

Because _A ∪ B ⊇ A_ and _A ∪ B ⊇ B_ , each union corresponds to a span, 



<!-- Start of picture text -->
A A ∪ B B<br><!-- End of picture text -->

Moreover, notice that because _A ⊇ A∩B_ and _B ⊇ A∩B_ , this corresponds to a cospan, 



<!-- Start of picture text -->
A A ∩ B B<br><!-- End of picture text -->

Intuitively, Definition 6 states that in the graph of open sets for a topology, all reasonable opportunities for spans and cospans exist. 

Conversely, we can obtain a topology from a partially ordered set in a natural way. Recalling that directed acyclic graphs naturally yield partially ordered sets (see Corollary 1), this topology reflects the structure of the dependencies between variables represented in the graph. In many applications, this topology is all that is needed to specify all of the submodels and tests within a larger model. 

Given a set _P_ with a partial order _≤_ and an element _x ∈ P_ , we can consider all paths in the directed acyclic graph for _P_ that start at _x_ and end somewhere else. The set of possible destinations with source _x_ is 



<!-- Start of picture text -->
{y ∈ P :  x ≤ y}.<br><!-- End of picture text -->

The _Alexandrov topology Alex_ ( _P, ≤_ ) is defined by taking every possible union of these sets. That is, we define 



<!-- Start of picture text -->
� {y ∈ P :  x ≤ y}<br>x∈S<br><!-- End of picture text -->

to be an open set, where _S ⊆ P_ arbitrary. 

**Lemma 2.** _(see [1]) The Alexandrov topology is a topology._ 

The point of Lemma 2 is that one can manufacture _all relevant_ spans and cospans for use in building and testing hypotheses, and as a result, Lemma 2 is sometimes called the _Alexandrov construction_ . Alexandrov construction is valuable because it reveals places for comparison that were implicit in the original dependency graph. 

In some cases, the construction does not reveal any new spans or cospans. This is what happens when we apply the Alexandrov construction to a pre-existing span. 

**Example 7.** (Search and rescue) Consider the unfortunate incident of the submersible _Titan_ . While on an underwater expedition to the wreck of the _Titanic_ , the hull of the _Titan_ collapsed, resulting in an implosion that was detected by various underwater acoustic (sound) sensors. Based upon the arrival times of the sound wave pulse, rescuers attempted [6] to find the destroyed _Titan_ . They ultimately succeeded in finding the wreckage several days later after an extensive search of the area [2]. 

This situation can be modeled as a directed graph in which a vertex _X_ represents the time and location of implosion, and (say) six sensors _S_ 1, 

15 

_S_ 2, _S_ 3, _S_ 4, _S_ 5, and _S_ 6 recorded the sound pulse’s arrival time. Since the true (but unknown) time and location of the implosion determines the pulse arrival times at each of the sensors, the structure of the directed graph could be as follows, 



<!-- Start of picture text -->
S 1 S 2 S 3<br>X<br>S 4 S 5 S 6<br><!-- End of picture text -->

In this model, each sensor _S_ 1, _. . ._ , _S_ 6 has a known location, but since these are not in dispute they do not show up as vertices in the graph. The Alexandrov topology associated to this graph consists of all unions of the following sets, 



<!-- Start of picture text -->
∅, {S 1 }, {S 2 }, {S 3 }, {S 4 }, {S 5 }, {S 6 }, {X, S 1 , S 2 , S 3 , S 4 , S 5 , S 6 }.<br><!-- End of picture text -->

In total, there are 2<sup>6</sup> + 1 = 65 open sets in the topology. Note that the edges of the graph tell you that if you include _X_ , all of its descendants “come along” as the definition of topology is now in play. This tells us that the moment _X_ is known, then predictions are available for _all_ sensors, regardless of whether they were observed or not. 

From a modeling perspective, most of these open sets are uninformative, because the spans they imply are already present in the original graph. For instance, 



<!-- Start of picture text -->
{S 1 } {S 1 , S 2 } {S 2 }<br><!-- End of picture text -->

does not help us find the unknown location of the _Titan_ because _X_ is not an element of any of the three sets. The only informative span is the one centered on _{X, S_ 1 _, S_ 2 _, S_ 3 _, S_ 4 _, S_ 5 _, S_ 6 _}_ , yet this span corresponds to the original graph anyway. 

Although the location of the _Titan_ could be inferred from four time observations, say _S_ 1, _S_ 2, _S_ 3, _S_ 4, this would imply a different topology than the one we have defined. In particular, such a topology would have 



<!-- Start of picture text -->
{X, S 1 , S 2 , S 3 , S 4 }<br><!-- End of picture text -->

as an open set. This set is not open in the topology we obtained from the graph. 

We can also iterate the construction, starting with a graph to create a topology, and from that topology obtain a new graph structure that includes these hidden spans. Applying the iterated Alexandrov construction to a cospan can reveal a “hidden” span. Revealing a hidden span is useful for the binocular rivalry case, as highlighted in the next example. 

16 

**Example 8.** (Overlapping vision topology) Recall that in the overlapping vision example (Example 1), we started with the graph with one cospan, 



<!-- Start of picture text -->
L R<br>B<br><!-- End of picture text -->

If we form the Alexandrov topology for this graph, all open sets are unions of the following five sets, 

#### _∅, {B}, {L, B}, {R, B}, {L, R, B}._ 

We can organize these into a new directed graph, where an edge corresponds to the superset relation. To start, we replace each vertex in the original graph with a set containing itself and all of its descendants. For instance, since _{L, B} ⊃{B}_ , we have an edge _{L, B} →{B}_ . The resulting graph for the Alexandrov topology is 



<!-- Start of picture text -->
{L, R, B}<br>{L, B} {R, B}<br>{B}<br>∅<br><!-- End of picture text -->

Notice that each of the vertices _L_ , _R_ , _B_ in the original graph are present in the Alexandrov topology graph. Namely _L_ corresponds to _{L, B}_ , _R_ corresponds to _{R, B}_ , and _B_ corresponds to _{B}_ . The edges in the original graph are also present in the Alexandrov topology graph. To simplify notation a bit for this specific example, we can ignore _∅_ and rename each of the vertices to obtain 



<!-- Start of picture text -->
V<br>L R<br>B<br><!-- End of picture text -->

The Alexandrov topology has revealed the presence of a hidden span (centered on _V_ ) lurking within our original model! Since spans build complex hypotheses, we should expect to see some additional modeling opportunities. Indeed, the open set _V_ = _{L, R, B}_ has two rather different 

17 

interpretations. In one interpretation, which is _causal_ , _V_ represents the “actual” scene. Although it cannot be sensed directly, it determines what each eye sees. This determination is encoded in the two edges _V → L_ and _V → R_ . In the other interpretation, which is _explanatory_ , _V_ represents the “reconstructed” scene within the mind. 

The difference between the two interpretations is subtle. The causal interpretation states that “because the scene _V_ is this way, it causes the left eye _L_ to perceive the following sense data...” The explanatory interpretation states that “the scene _V_ being this way explains why the left eye _L_ perceived the sense data it did.” At this point in the chapter, we cannot distinguish between these two interpretations. While the edges _V → L_ and _V → R_ might have different mathematical functional expressions (Example 13 gives two such), this need not be the case. It is only when we discuss _assignment supports_ (Definition 8) that the interpretations necessarily differ, as shown in Example 16. 

If a span and a cospan are already related to each other, then the iterated Alexandrov construction will not reveal anything else new. **Example 9.** (Lightning topology) Recall the lightning example (Example 4), which considered the graph 



<!-- Start of picture text -->
X<br>A B<br>T<br><!-- End of picture text -->

The Alexandrov topology is 

_∅, {T }, {A, T }, {B, T }, {X, A, B, T }._ 

Although _A_ and _B_ do not completely determine the location on their own, they do agree on _T_ , the flash time. It happens that _A_ and _B_ can constrain the strike location in R<sup>2</sup> to one or two locations by intersecting circles. If there are more sensors, like the search and rescue example (Example 7), then one can constrain the location completely. 

## **6 Sheaves: Stating a local-to-global hypothesis** 

Once again, our perspective is that spans build models and cospans test them. For a given modeling framework, a topology characterizes all of the spans and cospans that are relevant to a variable dependency graph. A _sheaf_ fully describes a model by adding the variables themselves and their functional relationships to the topology (and hence the variables, observations, and dependency relationships). As a result, the sheaf specifies all of the relevant functional dependencies between variables in a model. 

18 

With these in hand, we can test these functional dependencies for internal consistency of the model. 

The complexity of the sheaf definition below simply amounts to redrawing the original graph with richer labels. When we redraw the graph with all the data required by Definition 7, we emphasize this fact by saying that we have drawn a _sheaf diagram_ rather than a graph. We use special notation to reflect this as well, 

- The name of the sheaf uses a single capital script character, for instance _S_ . 

- If _v_ is a vertex, the label within the sheaf diagram uses “( _v_ )” after the name of the sheaf, like _S_ ( _v_ ), suggesting that part of the definition of the sheaf specifies a function whose domain is the set of vertices. 

- If _e_ is an edge _a → b_ , the label within the sheaf diagram uses “( _e_ )” or “( _a → b_ )” after the name of the sheaf, like _S_ ( _e_ ) or _S_ ( _a → b_ ). If we use the latter notation, there is no confusing the labels of vertices of edges. 

With this in mind, the formal definition of a sheaf follows. 

**Definition 7.** Suppose that _G_ = ( _V, E_ ) is a directed graph. A _sheaf S of sets on G_ (briefly a _sheaf on G_ ) consists of the following information: **Stalks:** To each vertex _v_ in _V_ , the sheaf _S_ assigns a set _S_ ( _v_ ), called the _stalk at v_ , 

**Restrictions:** To each edge _e_ = ( _v_ 1 _→ v_ 2) in _E_ , _S_ assigns a function _S_ ( _e_ ) : _S_ ( _v_ 1) _→S_ ( _v_ 2), called the _restriction on e_ , 

such that if there are multiple paths _s_ = _v_ 1 _→· · · → vn_ = _d_ starting at a vertex _s_ and ending at a vertex _d_ , then the composition of functions 

( _S_ ( _vn−_ 1 _→ vn_ )) _◦· · · ◦_ ( _S_ ( _v_ 1 _→ v_ 2)) 

depends only on _s_ and _d_ , so that we may write _S_ ( _s → d_ ) without ambiguity. 

The condition about path independence is usually stated as, “the diagram of a sheaf is commutative,” or “a sheaf diagram commutes.” Commutativity of the sheaf diagram is a consistency check on the structure of the model. If there is a dependency between variables, then commutativity ensures that there is a well defined way to functionally predict one from the other. 

**Example 10.** Suppose we start with a small directed graph 



<!-- Start of picture text -->
C<br><!-- End of picture text -->



<!-- Start of picture text -->
A B<br><!-- End of picture text -->

We can build a sheaf _S_ on this graph by specifying the stalks and the restrictions. Formally, the definition requires three stalks, on _A_ , _B_ , and _C_ , and three restrictions, on _A → B_ , _A → C_ , and _C → B_ . We have 

19 

considerable freedom in specifying these data. For instance, we might define the stalk on _A_ by 



<!-- Start of picture text -->
S ( A ) = R .<br><!-- End of picture text -->

Let us make the same definition for the other stalks, too, so that 



<!-- Start of picture text -->
S ( B ) = R ,<br><!-- End of picture text -->

and 



<!-- Start of picture text -->
S ( C ) = R .<br><!-- End of picture text -->

The sheaf diagram has the same shape as the original graph, so we can simply write the restrictions as labels on the edges of the graph. Here is one possible choice of restrictions that satisfies the definition of a sheaf, 



<!-- Start of picture text -->
R<br>h ( x )=2 x g ( x )= x +17<br>R R<br>f ( x )=2 x +17<br><!-- End of picture text -->

Unpacking this into the notation specified in Definition 7, the restriction on _A → B_ is the function _f_ , which we can write as 



<!-- Start of picture text -->
S ( A → B ) =  f,<br><!-- End of picture text -->

or if we want to express it more fully, 



<!-- Start of picture text -->
( S ( A → B )) ( x ) =  f ( x ) = 2 x  + 17 .<br><!-- End of picture text -->

Finally, the commutativity condition is that the restriction along _A → B_ must be the composition of the restrictions along _A → C_ and _C → B_ , expressed by the equation 



<!-- Start of picture text -->
f ( x ) =  g ( h ( x )) = ( g ◦ h )( x ) .<br><!-- End of picture text -->

Notice that this holds because 



<!-- Start of picture text -->
f ( x ) = 2 x  + 17<br>=  h ( x ) + 17<br>=  g ( h ( x )) .<br><!-- End of picture text -->

In some cases, the commutativity constraint is trivially satisfied. 

**Example 11.** (Search and rescue sheaf) We can build a sheaf _T_ for the search and rescue example (Example 7) by labeling each vertex with the set of possible values each variable can take. The edges of the graph are promoted to being functions between these sets. Each of the times recorded by the sensors are single real numbers, so this means that _T_ ( _Sk_ ) = R. The submersible’s location at the time of its implosion is given by four real numbers—three for position ( _x, y, z_ ) and one for implosion time _t_ —so 

20 

we should define _T_ ( _X_ ) = R<sup>4</sup> . Schematically, the sheaf will have a diagram like the following, 



<!-- Start of picture text -->
T  ( S 1) = R T  ( S 2) = R T  ( S 3) = R<br>T  ( X ) = R 4<br>T  ( S 4) = R T  ( S 5) = R T  ( S 6) = R<br><!-- End of picture text -->

As noted above, the graph structure of the sheaf diagram is exactly the same as the graph in the search and rescue example (Example 7). Each of the vertices in the original graph are now labeled with the corresponding stalks of _T_ . 

We still have to define the restrictions. From the structure of the diagram, the path independence condition in Definition 7 is satisfied automatically, since there is at most one path between any pair of vertices. For simplicity, let us assume all of the sensors are surface-based sensors, so the _z_ coordinates of their locations are all zero. If sensor _k_ is located at ( _xk, yk,_ 0), then the arrival time of the implosion’s sound at that sensor is captured by the restrictions of _T_ , 



<!-- Start of picture text -->
� ( x − xk ) 2 + ( y − yk ) 2 +  z 2<br>( T  ( X → Sk )) ( x, y, z, t ) =  t  + ,<br>v<br><!-- End of picture text -->

where _v_ is the speed of sound through the water. In other words, _T_ ( _X → Sk_ ) specifies precisely what sound pulse arrival time sensor _Sk_ would have measured, if the implosion were to have occurred at location ( _x, y, z_ ) at time _t_ . The restrictions thereby capture the physical modeling assumptions we make about sound transmission through the water. 

Of course, the commutativity condition is not always trivial, as the next example shows. 

**Example 12.** (Lightning sheaf) Recall the lightning example (Example 4), about two observers experiencing the same lightning flash. If we build a sheaf _L_ to represent this problem setting, it should be clear that the stalk for _X_ should represent the location and time of the lightning strike. Therefore, _L_ ( _X_ ) = R<sup>2</sup> _×_ R<sup>_∼_</sup> = R<sup>3</sup> . Each observer records two times, namely the flash time and the thunder time, so _L_ ( _A_ ) = _L_ ( _B_ ) = R<sup>2</sup> . Finally, the flash time consists of one measurement, so _L_ ( _T_ ) = R. The sheaf diagram again matches that of the original graph structure. 



<!-- Start of picture text -->
R 3<br>R 2 R 2<br>R<br><!-- End of picture text -->



<!-- Start of picture text -->
21<br><!-- End of picture text -->

The top two restrictions in the diagram are very similar to those in the search and rescue sheaf example (Example 11), 



<!-- Start of picture text -->
( L ( X → A )) ( x, y, t ) = ( t, t  + 1 /v � ( x − xA ) 2 + ( y − yA ) 2 ) ,<br><!-- End of picture text -->



<!-- Start of picture text -->
( L ( X → B )) ( x, y, t ) = ( t, t  + 1 /v � ( x − xB ) 2 + ( y − yB ) 2 ) ,<br><!-- End of picture text -->

where _v_ represents the speed of sound, and ( _xA, yA_ ) and ( _xB, yB_ ) are the locations of the observers. The bottom two restrictions in the diagram simply discard the thunder times, so 



<!-- Start of picture text -->
( L ( A → T )) ( t 1 , t 2) =  t 1 .<br><!-- End of picture text -->

and 



<!-- Start of picture text -->
( L ( B → T )) ( t 1 , t 2) =  t 1 .<br><!-- End of picture text -->

Unlike in the search and rescue sheaf (Example 11), where commutativity was automatic (because all paths were of length 1), now we need to check it, 



<!-- Start of picture text -->
( L ( A → T ))  ◦ ( L ( X → A )) ( x, y, t ) = ( L ( A → T )) ( t, t  + 1 /v � ( x − xA ) 2 + ( y − yA ) 2 )<br>=  t<br>= ( L ( B → T )) ( t, t  + 1 /v � ( x − xB ) 2 + ( y − yB ) 2 )<br>= ( L ( B → T ))  ◦ ( L ( X → B )) ( x, y, t ) .<br><!-- End of picture text -->

While the restrictions in the search and rescue and lightning examples are derived by physical assumptions, this need not always be the case. The binocular rivalry case instead encodes neurological connection assumptions. 

**Example 13.** (Overlapping vision sheaf) We have two possible graphs that describe overlapping vision, from Examples 1 and 8, 



<!-- Start of picture text -->
V<br>L R L R<br>B B<br><!-- End of picture text -->

Since both agree on the lower portion of the graph, let us start there. Suppose for simplicity that each eye has _n_ rod receptors, and that _m_ rod receptors in each eye are able to see the overlap region between the two eyes. Each rod receptor senses a gray scale brightness value, which we will represent by a single real number in R. The stalk _S_ ( _L_ ) should be interpreted as saying that the stalk over _L_ consists of a vector that lists the brightness sensed by each rod in the left eye. This suggests that a sheaf _S_ describing the situation will have the following stalks 

_S_ ( _L_ ) = R<sup>_n_</sup> _, S_ ( _R_ ) = R<sup>_n_</sup> _, S_ ( _B_ ) = R<sup>_m_</sup> _._ 

22 

The restrictions follow the pattern of the graph, so they fit into a diagram 



<!-- Start of picture text -->
R n R n<br>R m<br><!-- End of picture text -->

The restrictions need to do two things: 

1. Remove the values of receptors that are not able to sense the overlap region, and 

2. Perform a transformation to account for the fact that rod receptors in the left and right eyes that can sense the same part of the scene will receive different amounts of light due to geometry. 

These two requirements make the restrictions in _S_ trace the neurological “wiring” of the optic nerves into the brain. While (1) consists of removing components in the vector, (2) is in general quite complicated (yet does not have a significant effect for images far from the eyes, so we will simply ignore this effect). For instance, if the stalk _S_ ( _L_ ) is organized so that the first _n − m_ values in R<sup>_n_</sup> correspond to rod receptors that are unable to see the overlap, then the restriction map could simply be 



<!-- Start of picture text -->
( S ( L → B )) ( ℓ 1 , . . . , ℓn−m, ℓn−m +1  . . . ℓn ) = ( ℓn−m +1 , . . . , ℓn ) .<br><!-- End of picture text -->

If we are using the smaller graph as our starting point, the above specification has completely defined our sheaf _S_ . As promised, the cospan _L → B ← R_ corresponds to a test for consistency between the two eyes. The test is simply that the image projected on the retina from both eyes agrees on the overlap, 

( _S_ ( _L → B_ )) ( _ℓ_ 1 _, . . . , ℓn−m, ℓn−m_ +1 _. . . ℓn_ ) = ( _ℓn−m_ +1 _, . . . , ℓn_ ) = ( _b_ 1 _, . . . , bm_ ) _,_ and 

( _S_ ( _R → B_ )) ( _r_ 1 _, . . . , rn−m, rn−m_ +1 _. . . rn_ ) = ( _rn−m_ +1 _, . . . , rn_ ) = ( _b_ 1 _, . . . , bm_ ) _,_ hence 



<!-- Start of picture text -->
( ℓn−m +1 , . . . , ℓn ) = ( b 1 , . . . , bm ) = ( rn−m +1 , . . . , rn ) .<br><!-- End of picture text -->

If we are instead using the larger graph that includes _V_ , although the cospan _L → B ← R_ still provides a test, there is more to the story, because we now get to define the span _L ← V → R_ . One simplistic definition (corresponding to the “explanatory” interpretation in the overlapping vision topology example (Example 8)) is simply that 



<!-- Start of picture text -->
S ( V  ) = R 2 n−m ,<br><!-- End of picture text -->

which lists all of the rod receptors in both eyes, accounting for the “duplicate” receptors in the overlap. 

But more interesting definitions are possible and worth considering, because spans build complex hypotheses. 

23 

**Example 14.** (Vision with depth) Taking the “causal” interpretation in the overlapping vision topology example (Example 8), we might suppose the visual field contains exactly one spherical object located at a position R<sup>3</sup> (with whatever units and coordinate systems are convenient). Although context will usually assist the viewer in determining the size and distance to this spherical object, we will abstract that idea, and assume that the viewer knows the size of the object so that they can estimate its distance. We could therefore define 



<!-- Start of picture text -->
S ( V  ) = R 3 .<br><!-- End of picture text -->

In this case, the restrictions _S_ ( _V → L_ ) and _S_ ( _V → R_ ) do “real work,” a more complex calculation than simply deleting items from a list. Because they are functions R<sup>3</sup> _→_ R<sup>_n_</sup> , they predict the image projected on the retina from the spherical object, given its stated location. 

Implicit in the images on the retinas is the apparent size of the object. The restrictions _S_ ( _L → B_ ) and _S_ ( _R → B_ ) implicitly involve the estimated location of the object, derived from its apparent size and location on each retina individually. The restriction _S_ ( _V → B_ ) provides a new consistency constraint on the model, because the these estimated from the left eye and the right eye must agree! This is expressed by the pair of equations 

#### _S_ ( _V → B_ ) = _S_ ( _L → B_ ) _◦S_ ( _V → L_ ) = _S_ ( _R → B_ ) _◦S_ ( _V → R_ ) _,_ 

that enforce commutativity of the diagram. 

Suppose that _S_ ( _B_ ) = R<sup>_m_</sup> as before, representing the otherwise unprocessed scene in the overlap region. Parallax error will prevent the two eyes from seeing exactly the same view of the sphere, so it will be impossible for them to agree. If the sphere is far enough away, the parallax error will be small enough that it could be neglected. But in the strictest sense, _choosing S_ ( _B_ ) = R<sup>_m_</sup> _breaks the sheaf commutativity condition_ . 

A better choice is to define _S_ ( _B_ ) = R<sup>3</sup> . The resulting sheaf diagram 

is 



<!-- Start of picture text -->
S ( V  ) = R 3<br>S ( L ) = R n S ( R ) = R n<br>S ( B ) = R 3<br><!-- End of picture text -->

For this to work, the restrictions _S_ ( _L → B_ ) and _S_ ( _R → B_ ) imply that the optical system attempts to infer the position of the sphere from each eye _independently_ from its apparent size and position, and that these independent estimates are compared for consistency. More explicitly, the restriction _S_ ( _L → B_ ), being a function R<sup>_n_</sup> _→_ R<sup>3</sup> , means that the left eye assesses not only the angular position of the sphere (its azimuth and elevation, for instance), but also its distance (from its apparent size). 

The interpretation of this final sheaf diagram is interesting, because although _S_ ( _V_ ) and _S_ ( _B_ ) are equal as sets, they mean different things. 

24 

Specifically, being the center of a span, _S_ ( _V_ ) represents the hidden latent model of external reality, which in this case consists of a single sphere. On the other hand, being the center of a cospan, _S_ ( _B_ ) represents a consistency test within the brain, as it tries to combine the scenes between the two eyes. We can then argue that the restriction _S_ ( _V → B_ ) should be an identity function R<sup>3</sup> _→_ R<sup>3</sup> , which says that the model of reality within the brain, constructed by each eye’s depth perception, should agree with the external reality. This gives a strong notion of model self-consistency. 

Failure of commutativity means that there is an ambiguity about how to make the prediction. 

**Example 15.** Referring back to the road trip example (Example 3), attempting to build a sheaf means explaining exactly how the travel time predictions are computed. At each waypoint, we report the accumulated travel time in hours, which is a real number R. When traveling from one waypoint to the next, we simply need to add the predicted travel time, which was written in Example 3 by labeling the edge with a number of hours. Without belaboring the notation (especially because there would be many functions written out!), the proposed sheaf diagram (with restrictions summarized on the edges) is the following, 



<!-- Start of picture text -->
R +3 R +1 R +1 R +1 R +1 R<br>+0 . 7<br>+1 +0 . 7<br>R +1 R<br>+0 . 7<br>+1 . 1<br>+3 +0 . 7<br>R R R R<br>+1 . 5<br>+2<br>+2 +0 . 8<br>+2 +0 . 8<br>R R R +1<br>+1 . 7<br><!-- End of picture text -->

This is _not the diagram of a sheaf_ because the commutativity requirement is not met. In particular, consider the subdiagram corresponding to _BOS_ , _WOR_ , and _PRD_ 



<!-- Start of picture text -->
BOS WOR R +1 R<br>+0 . 7<br>+1 . 1<br>PRD R<br><!-- End of picture text -->

The travel time estimate along the path _BOS → WOR → PRD_ is 1 _._ 7 hours, but the estimate for traveling directly _BOS → PRD_ is only 1 _._ 1 hours. This means that the diagram does not commute, because starting at _BOS_ and ending at _PRD_ depends on the path taken. 

25 

## **7 Consistency: Inferences from observations** 

In this section, we will supply enough detail to a model so as to provide a quantitative test statistic for measuring the fit between a thus-far consistent model (a sheaf) and observations of the variables in the model. 

### **7.1 Perfect consistency: sections of a sheaf** 

**Definition 8.** Suppose that _S_ is a sheaf on a directed graph _G_ = ( _V, E_ ), and that _S ⊆ V_ is a collection of vertices. An _assignment to S supported on A_ is an element of the Cartesian product 



<!-- Start of picture text -->
� S ( x ) ,<br>x∈A<br><!-- End of picture text -->

which can also be thought of as a vector of values indexed by the elements of _A_ . If _A_ = _V_ , then we say the assignment is a _global assignment_ . 

The support of an assignment declares what was actually observed. Vertices outside of the support are assumed to be latent, not observed directly, or otherwise inaccessible. This does not have to be a hard and fast distinction. We can start with a small support with actual observations, try to impute missing data, or try to infer latent variables, and then use these iteratively to expand the support. 

When an assignment is consistent on its support, it is called a _section_ . 

**Definition 9.** Suppose that _G_ = ( _V, E_ ) is a directed acyclic graph, and we endow _G_ with its partial order _≤_ (Corollary 1). A _section_ of a sheaf _S_ on a directed graph _G_ is an assignment _s_ supported on _A_ such that 

1. _A_ is an open set in _Alex_ ( _G_ ), which means that _A_ is upwardly closed, that is, if _x ∈ A_ and _x ≤ y_ , then _y ∈ A_ , and 

2. for all _x, y_ in _A_ , such that _x ≤ y_ , we have that _sy_ can be computed from _sx_ by applying the restriction _S_ ( _x → y_ ), or equivalently, 

#### _sy_ = ( _S_ ( _x → y_ )) ( _sx_ ) _._ 

If there is a well defined way to predict variables, then there is a sense in which additional spans (not present in the graph but are present in the topology) can be predicted. 

**Example 16.** (Sections of both vision sheaves) Recall the overlapping vision sheaf (Example 13) and the vision with depth sheaf (Example 14) to describe binocular rivalry. If we start with the smaller sheaf, with diagram 



<!-- Start of picture text -->
S ( L ) = R n S ( R ) = R n<br>S ( B ) = R m<br><!-- End of picture text -->

26 

the set of assignments is 



<!-- Start of picture text -->
S ( L )  × S ( R )  × S ( B ) = R n ×  R n ×  R m ∼ = R 2 n + m ,<br><!-- End of picture text -->

in which a typical element is a vector 



<!-- Start of picture text -->
( ℓ 1 , . . . , ℓn, r 1 , . . . , rn, b 1 , . . . , bm ) .<br><!-- End of picture text -->

Not all of these assignments are consistent. The equations describing agreement between the left and right eye’s views with the overlap view, namely 



<!-- Start of picture text -->
( S ( L → B )) ( ℓ 1 , . . . , ℓn−m, ℓn−m +1  . . . ℓn ) = ( ℓn−m +1 , . . . , ℓn ) = ( b 1 , . . . , bm ) ,<br><!-- End of picture text -->

( _S_ ( _R → B_ )) ( _r_ 1 _, . . . , rn−m, rn−m_ +1 _. . . rn_ ) = ( _rn−m_ +1 _, . . . , rn_ ) = ( _b_ 1 _, . . . , bm_ ) _,_ are exactly the conditions that define a section. The set of all sections is a vector space of dimension R<sup>2</sup><sup>_n−m_</sup> , since there is redundancy between the values of the receptors in the overlap. 

Notice something interesting: the set of sections we found is exactly the same as one of the possible choices for the stalk _S_ ( _V_ ) listed in the overlapping vision sheaf example (Example 13). _The sections have recovered the stalk on the hidden span in the sheaf diagram!_ 

We can now resolve the difference between the causal and explanatory interpretations highlighted in the overlapping vision example (Example 1). If we consider the sheaf with _V_ present, namely 



<!-- Start of picture text -->
S ( V  ) = R 2 n−m<br><!-- End of picture text -->



<!-- Start of picture text -->
S ( L ) = R n S ( R ) = R n<br>S ( B ) = R m<br><!-- End of picture text -->

this has the same set of sections as the previous sheaf. The explanatory and causal interpretations can be distinguished by the support of the assignment under discussion. The causal interpretation corresponds to the case where the scene _V_ is in the support of the assignment, and the explanatory interpretation corresponds to the case where _V_ is not in the support. If we suppose that the model and observations are consistent, this means that we take an assignment _a_ with its stated support and extend it into a section. 

Taking the causal interpretation, where _V_ is in the support, the value _a_ ( _V_ ) _∈_ R<sup>2</sup><sup>_n−m_</sup> determines the values of the section at _L_ , _R_ , and _B_ . In short, by extending this assignment to a section, the scene determines what the eyes see. 

Taking the explanatory interpretation, where _V_ is not in the support, both values _a_ ( _L_ ) _∈_ R<sup>_n_</sup> and _a_ ( _R_ ) _∈_ R<sup>_n_</sup> which agree on _B_ allow us to infer the value at _V_ . Briefly, by extending this assignment to a section, the two compatible scenes from both eyes determine what the mind perceives. 

27 

There is yet more modeling freedom. If we take the vision with depth sheaf (Example 14), the one in which a single spherical object is in view and the eyes each independently assess distance to the sphere, the sheaf diagram we found was 



<!-- Start of picture text -->
S ( V  ) = R 3<br>S ( L ) = R n S ( R ) = R n<br>S ( B ) = R 3<br><!-- End of picture text -->

where we have not shown all of the restriction maps, because they can be inferred by commutativity. Since the assignments for this sheaf include the stalk _S_ ( _V_ ), they list the location of the sphere, the left eye’s view, the right eye’s view, and the inferred location of the sphere made independently by each eye. A section enforces consistency between all of these. Since _V_ sits at the top of the diagram in a span, each section is _completely_ determined by R<sup>3</sup> , the location of the sphere. 

Above, examining the sections of both vision sheaves (Example 16) showed that a candidate stalk for a hidden cospan can be inferred from the rest of the sheaf diagram. This is a special case of a more general phenomenon, which (as in the example), plays a useful role in distinguishing between causal and explanatory interpretations of a model. 

Computing sections of sheaves is computationally rich enough to encode complex logical models. In fact, nearly all of the examples in this chapter fall under the conditions discussed in [5] which establishes that computing sections of sheaves is NP-complete. 

**Example 17.** Consider a logic puzzle in which there are four characters, 

1. Alice (female), 

2. Bob (male), 

3. Chris (gender unclear), and 

4. Dillon (gender unclear). 

Each of the characters is wearing a shirt of a different color, which could be Red, Yellow, Green, or White. 

The logic puzzle specifies three clues, 

1. The yellow shirt is on a male. 

2. Chris and Dillon comment about the two others. Chris says to Dillon: “She’d look better in that green shirt he’s wearing!” Dillon replies to Chris: “I’m offended that you would make remarks about a woman’s clothing. You guys don’t understand us women!” 

3. Alice comments that she loves the red shirt she is wearing. 

28 

Table 3: Table of values for the stalk over _M_ in Example 17. (Blank cells are not yet known <u>given</u> the clues.) 

|Character|Red|Yellow|Green|White|
|---|---|---|---|---|
|Alice|1|0|0|0|
|Bob|0|0|1|0|
|Chris|0||0||
|Dillon|0||0||



In order to encode this puzzle as a sheaf, we start by formalizing a proposed solution as a table with four rows (characters) and four columns (shirt colors). One can fill each cell with a 1 if the character is wearing the specified shirt color, or with a 0 otherwise. Since each character is wearing a shirt with one color, each row will sum to 1. Since each color shirt is on exactly one character, each column will sum to 1 as well. 

The remaining clues are a little more subtle, and make use of the machinery we have built thus far. Table 3 shows the table after noting information from clues (2) and (3); blank entries are not yet known. We start by building a graph with a single span, where the solution (unknown) is the central vertex, 



<!-- Start of picture text -->
R 0 M C 0<br>R 1 C 1<br>R 2 C 2<br>R 3 X 1 X 2 X 3 X 4 C 3<br><!-- End of picture text -->

The specification of the problem will start as a sheaf on the above graph _and_ an assignment supported on 

#### _{R_ 0 _, R_ 1 _, R_ 2 _, R_ 3 _, C_ 0 _, C_ 1 _, C_ 2 _, C_ 3 _, X_ 1 _, X_ 2 _, X_ 3 _, X_ 4 _}._ 

The _Rn_ refer to sums of rows, the _Cn_ refer to sums of columns, and the _Xn_ refer to additional clues in the puzzle. The solution to the logic puzzle extends the assignment to a section supported on the entire graph. 

The stalks of our sheaf should be built from Boolean values _{_ 0 _,_ 1 _}_ or integers Z. However, there is no harm in enlarging these sets to R. Noting that there are 16 entries in Table 3, we should define _S_ ( _M_ ) = R<sup>16</sup> . To keep organized, we will read the entries in _row major_ order, starting with 0. 

As an example, this means that the third entry in the vector of length 16 refers to whether Alice is wearing Green, and the seventh entry refers to whether Bob is wearing Green. 

With this in mind, the sheaf has the following stalks, 

29 

- _S_ ( _M_ ) = R<sup>16</sup> for the solution, 

- _S_ ( _R_ 0) = _S_ ( _R_ 1) = _S_ ( _R_ 2) = _S_ ( _R_ 3) = R for the row sums, 

- _S_ ( _C_ 0) = _S_ ( _C_ 1) = _S_ ( _C_ 2) = _S_ ( _C_ 3) = R for the column sums, and 

- _S_ ( _X_ 1) = _S_ ( _X_ 2) = _S_ ( _X_ 3) = _S_ ( _X_ 4) = R for the remaining conditions. 

We can encode the row and column sums into the sheaf by using the condition for a section, since we can make an equation like, 



<!-- Start of picture text -->
( S ( M → R 0)) ( m 0 , . . . , m 15) =  s ( R 0)<br>3<br>� mi =  m 0 +  m 1 +  m 2 +  m 3 = 1 .<br>i =0<br><!-- End of picture text -->

Notice that this defines two pieces of data: the restriction map ( _S_ ( _M → R_ 0)) and the value of the assignment at _R_ 0. 

Repeating that structure, the row sums are enforced by a restriction map for _k_ = 0 _, . . . ,_ 3, 



<!-- Start of picture text -->
3<br>( S ( M → Rk )) ( m 0 , . . . , m 15) = � m 4 k + i,<br>i =0<br><!-- End of picture text -->

with the constraint that the assignment takes the following values, 



<!-- Start of picture text -->
s ( R 0) = 1 , s ( R 1) = 1 , s ( R 2) = 1 , s ( R 3) = 1 .<br><!-- End of picture text -->

Similarly, the column sums are enforced by the following restriction maps for _k_ = 0 _, . . . ,_ 3, 



<!-- Start of picture text -->
3<br>( S ( M → Ck )) ( m 0 , . . . , m 15) = � mk +4 i,<br>i =0<br><!-- End of picture text -->

along with the following constraints on the values of the assignment, 



<!-- Start of picture text -->
s ( C 0) = 1 , s ( C 1) = 1 , s ( C 2) = 1 , s ( C 3) = 1 .<br><!-- End of picture text -->

Finally, we enforce a few more conditions by carefully chosen restriction maps and selecting values for part of the section we seek. The restriction map and assignment 



<!-- Start of picture text -->
( S ( M → X 1)) ( m 0 , . . . , m 15) =  m 6 , s ( X 1) = 1 ,<br><!-- End of picture text -->

follows from clue (2) stating that Bob wears Green. 

The pair of restriction maps and assignments 



<!-- Start of picture text -->
( S ( M → X 2)) ( m 0 , . . . , m 15) =  m 5 +  m 9 , s ( X 2) = 1 ,<br><!-- End of picture text -->

and 



<!-- Start of picture text -->
( S ( M → X 3)) ( m 0 , . . . , m 15) =  m 5 m 9 , s ( X 3) = 0 ,<br><!-- End of picture text -->

together follow from clues (1) and (2), stating that the Yellow shirt is either on Bob or Chris (because clue (2) implies that Dillon is female). Finally, clue (3) is enforced by 



<!-- Start of picture text -->
( S ( M → X 4)) ( m 0 , . . . , m 15) =  m 0 ,<br><!-- End of picture text -->

30 

#### and 

_s_ ( _X_ 4) = 1 _._ 

Given these restriction maps and assignment, the only value of an assignment that remains is on _M_ . The only Boolean-valued vector that satisfies all of the equations specifying that this assignment is a section is 

_s_ ( _M_ ) = (1 _,_ 0 _,_ 0 _,_ 0 _,_ 0 _,_ 0 _,_ 1 _,_ 0 _,_ 0 _,_ 1 _,_ 0 _,_ 0 _,_ 0 _,_ 0 _,_ 0 _,_ 1) _,_ 

This corresponds to the situation where 

- Alice is wearing Red, 

- Bob is wearing Green, 

- Chris is wearing Yellow, and 

- Dillon is wearing White. 

Note that there are many other sections with non-Boolean values, but being a logic problem, only Boolean values make sense. If one attempts to write this sheaf in software using real values instead of Boolean ones, one might accidentally find one of these other sections. This is a sign that the puzzle is not properly constrained for non-Boolean values. 

**Remark 2.** It is possible to generalize from sheaves defined on graphs (as we do in this chapter) to sheaves defined on topological spaces. In particular, the definition of a sheaf on a directed acyclic graph defines a sheaf on its Alexandrov topological space (a fact that holds with substantial generality [4]). This is important when one needs to distinguish between causal and explanatory interpretations of a problem. Since topological spaces contain all unions of open sets, this means that there can be no hidden spans nor hidden cospans. Hence a sheaf built upon a topological space will necessarily support both interpretations, since it forces both spans and cospans to exist. On the other hand, if the goal is to build models and test them using statistical tools, this distinction plays a diminished role. 

### **7.2 Handling approximation with pseudometrics** 

The logic puzzle example (Example 17) should give the reader confidence that sheaves and assignments are able to encode complex logical relationships, and that the process of extending an assignment on a subgraph to a section is able to describe a wide variety of problems. Nevertheless, Definition 9 makes sections rather brittle: an assignment is or is not a section. In many practical scenarios brittleness is undesirable, yet an approximate section is acceptable. The traditional way to approximate data and transformations is through the use of _continuity_ . If one can measure the size of a change, a function is _continuous_ if a small change on the input guarantees a small change on the output. We measure the size of changes by the use of a _pseudometric_ . 

**Definition 10.** If _X_ is a set, a _pseudometric d_ is a function _d_ : _X × X →_ [0 _, ∞_ ) that satisfies the following properties 

**Reflexivity** _d_ ( _x, x_ ) = 0, 

31 

**Symmetry** _d_ ( _x, y_ ) = _d_ ( _y, x_ ), 

**Nonnegativity** _d_ ( _x, y_ ) _≥_ 0, and **Triangle inequality** _d_ ( _x, z_ ) _≤ d_ ( _x, y_ ) + _d_ ( _y, z_ ). 

The pair ( _X, dX_ ) is a _pseudometric space_ . 

If _dX_ is a pseudometric on _X_ and _dY_ is a pseudometric on _Y_ , and _f_ : _X → Y_ is a function, a function _f_ is _Lipschitz continuous with constant K_ if the distance between its outputs is less than _K_ times the distance between its inputs. In other words, 



<!-- Start of picture text -->
dY  ( f ( x ) , f ( x ′ ))  ≤ K · d ( x, x ′ ) .<br><!-- End of picture text -->

One can interpret continuity as a kind of geometric consistency check on the specification of a model, because continuity ensures the stability of predictions made by the model. 

**Example 18.** (Vision model pseudometrics) In the case of the binocular rivalry examples, there are a few possible pseudometrics one might wish to consider. We have been treating the stalk _S_ ( _L_ ) = R<sup>_n_</sup> over the left eye as a vector, so it is natural to use the Euclidean distance. That is, if one considers two vectors of receptor values ( _x_ 1 _, . . . , xn_ ), and ( _x_ 1<sup>_′, . . . , x′_</sup> _n_<sup>),</sup> the distance _d_ is the square root of the component-wise sum of squares, namely 



<!-- Start of picture text -->
d (( x 1 , . . . , xn ) ,  ( x 1 ′ , . . . , x′ n )) = � |xi − x ′ i | 2 .<br>� i =1 n �1 / 2<br><!-- End of picture text -->

It is a classical argument (see [10], for instance) that this is a pseudometric. 

In the overlapping vision sheaf (Example 13), there are three restrictions that should be investigated for continuity, 



<!-- Start of picture text -->
( S ( L → B )) ( ℓ 1 , . . . , ℓn−m, ℓn−m +1  . . . ℓn ) = ( ℓn−m +1 , . . . , ℓn ) ,<br><!-- End of picture text -->



<!-- Start of picture text -->
( S ( R → B )) ( r 1 , . . . , rn−m, rn−m +1  . . . rn ) = ( rn−m +1 , . . . , rn ) ,<br><!-- End of picture text -->

and 



<!-- Start of picture text -->
S ( V → L ) : R 3 → R n .<br><!-- End of picture text -->

The first restriction (and its twin, naturally) is straightforward and can be handled directly, 



<!-- Start of picture text -->
d �( S ( L → B )) ( ℓ ) ,  ( S ( L → B )) ( ℓ ′ )� =  d �( ℓn−m +1 , . . . , ℓn ) ,  ( ℓ ′ n−m +1 , . . . , ℓ n ′ ) �<br>=<br>� |ℓn−m + i − ℓ ′ n−m + i | 2<br>� i =1 m �1 / 2<br>≤ � |ℓi − ℓ ′ i | 2<br>� i =1 n �1 / 2<br>≤ d � ℓ, ℓ ′ � ,<br><!-- End of picture text -->

which reveals that _S_ ( _L → B_ ) is Lipschitz with constant 1. 

If we consider the vision with depth sheaf (Example 14), involving the spherical object, then the restriction _S_ ( _V → L_ ) (and its twin _S_ ( _V → R_ )) 

32 

is more subtle. Evidently, the Euclidean distance makes sense for R<sup>3</sup> , the location of the sphere in the scene, since it is an physical distance. The definition of Lipschitz continuity for this restriction, 



<!-- Start of picture text -->
d �( S ( V → L )) ( x, y, z ) ,  ( S ( V → L )) ( x ′ , y ′ , z ′ )� ≤K � |x − x ′ | 2 +  |y − y ′ | 2<br>+ |z − z ′ | 2�1 / 2<br>= Kr,<br><!-- End of picture text -->

means that if we move the sphere by _r_ units, the vector of brightness values received by the left eye cannot change by more than _Kr_ units. For small movements _r_ of the sphere, the perceived scene can only change by small amounts. Although we have not defined an equation for _S_ ( _V → L_ ) or _S_ ( _L → B_ ) in this chapter<sup>3</sup> , any reasonable definition will have this property. 

### **7.3 Relaxing consistency under uncertainty** 

With these preliminaries about continuity established, we can finally define the main test statistic for a model specified by a sheaf, the _consistency radius_ . The consistency radius relaxes the equation in Definition 9 for a section from strict equality to a numerical value computed using pseudometrics. When one has a section, and Definition 9 is therefore satisfied, the consistency radius is 0. 

**Definition 11.** A sheaf _S_ on a directed acyclic graph _G_ = ( _V, E_ ) in which each stalk is a pseudometric space and each restriction is Lipschitz continuous with constant _K_ , will be called a _sheaf of pseudometric spaces_ . If _a_ is an assignment to a sheaf _S_ of pseudometric spaces on _G_ supported on an open set _U_ in _Alex_ ( _G_ ), the _k-norm consistency radius of a_ is the quantity given by 



<!-- Start of picture text -->
 1 /k<br>cS ( a, U ) := � ( wydy ( S ( x ≤ y ) ax, ay )) k ,<br> x � ∈U, y : x≤y <br><!-- End of picture text -->

where _wy_ is a positive real number called the _weight of y_ . For _k_ = _∞_ , because _∞_ -norms are defined using maxima, we define 



<!-- Start of picture text -->
cS ( a, U ) := x max ∈U, y max : x≤y wydy ( S ( x ≤ y ) ax, ay ) .<br><!-- End of picture text -->

Note that the fact that _U_ is open ensures that the consistency radius is well-defined. When emphasis is needed, we say _cS_ ( _a, U_ ) is a _local consistency radius_ if _U ⊂ V_ and a _global consistency radius_ if _U_ = _V_ . 

Consistency radius is a consistency check on an assignment against the model provided by the sheaf. Where the underlying graph has spans, a small consistency radius ensures that the latent model functionally determines the observations. When the graph has cospans, the consistency radius gives rise to general hypothesis tests. 

> 3We certainly could make such a definition, but the complexity of any realistic definition would obscure the point we are making here. 

33 

We will typically use the usual geometric distance ( _k_ = 2) and set the weights to specific values determined by the problem (to normalize variances, for instance, see Example 21), since then the sheaf framework we are building will generalize familiar concepts like variance and standard deviation. Minimizing consistency radius over a sheaf with a span is a general way to perform statistical inference. 

**Example 19.** (Least squares regression, reprise) Recall the linear regression example from Section 2, in which we wanted to find the best fit line _L_ for four points, _A_ , _B_ , _C_ , _D_ , where 



<!-- Start of picture text -->
A  = (0 , yA ) ,<br>B = (1 . 5 , yB ) ,<br>C = (1 . 5 , yC ) ,<br><!-- End of picture text -->

and 



<!-- Start of picture text -->
D = (3 , yD ) .<br><!-- End of picture text -->

We previously found that the sheaf diagram for this problem is 



<!-- Start of picture text -->
R<br>b<br>1 . 5 m + b 1 . 5 m + b<br>R R 2 R<br>3 m + b<br>R<br><!-- End of picture text -->

and the regression problem consists of finding the best way to extend the assignment _a_ 



<!-- Start of picture text -->
a ( A ) =  yA, a ( B ) =  yB, a ( C ) =  yC , a ( D ) =  yD.<br><!-- End of picture text -->

to take a value at _L_ . 

By the “best way to extend,” we mean the assignment should minimize the sum of squares of the errors at each data point. We now can show that this is actually just the 2-norm consistency radius with all 1 weights, as was claimed in Section 2. We can compute this quantity directly, 



<!-- Start of picture text -->
 1 / 2<br>cL ( a ) = � ( dy ( S ( x ≤ y ) ax, ay )) 2<br> x � ∈U, y : x≤y <br>=<br>�( dA ( S ( L ≤ A )( m, b ) , yA )) 2 + ( dB ( S ( L ≤ B )( m, b ) , yB )) 2 +<br>( dC ( S ( L ≤ C )( m, b ) , yC )) 2 + ( dD ( S ( L ≤ D )( m, b ) , yD )) 2�1 / 2<br><!-- End of picture text -->



<!-- Start of picture text -->
=<br>�( dA ( b, yA )) 2 + ( dB (1 . 5 m  +  b, yB )) 2 + ( dC (1 . 5 m  +  b, yC )) 2 + ( dD (3 m  +  b, yD )) 2�1 / 2<br>=<br>� |b − yA| 2 +  | 1 . 5 m  +  b − yB| 2 +  | 1 . 5 m  +  b − yC | 2 +  | 3 m  +  b − yD| 2�1 / 2 ,<br><!-- End of picture text -->

which is exactly the classical sum of squares of the errors. 

With this framing, the binocular rivalry problem is now a more elaborate framing of a missing data inference problem. 

34 

**Example 20.** (Overlapping vision consistency radius) The vision model pseudometric example (Example 18) already advocated choosing the Euclidean distance for the pseudometric in the binocular rivalry sheaf examples, so let us continue this. Start with the smaller sheaf, with diagram 



<!-- Start of picture text -->
S ( L ) = R n S ( R ) = R n<br>S ( B ) = R m<br><!-- End of picture text -->

and an assignment _a_ supported on _{L, R, B}_ given by 



<!-- Start of picture text -->
a  = ( ℓ 1 , . . . , ℓn, r 1 , . . . , rn, b 1 , . . . , bm ) .<br><!-- End of picture text -->

Let us choose all of the weights to be 1 for simplicity. The _k_ -norm consistency radius for this assignment can be computed directly by unpacking Definition 11 step-by-step, 



<!-- Start of picture text -->
cS ( a, {L, R, B} ) = � d{B}  (( S ( L → B )) ( ℓ 1 , . . . , ℓn ) ,  ( b 1 , . . . , bm )) k<br>+ d{B}  (( S ( R → B )) ( r 1 , . . . , rn ) ,  ( b 1 , . . . , bm )) k �1 /k<br>=  � |ℓn−m + i − bi| 2 + � |rn−m + i − bi| 2 1 /k<br>� i =1 m � k/ 2 � i =1 m � k/ 2  <br><!-- End of picture text -->

This is simply measuring the difference between the scenes from the left eye and right eye in the overlap region. If there is no difference at all (a section), then all of the terms above are zero. 

It is also enlightening to consider the case where the assignment is supported on _{L}_ , which models the situation where the right eye is covered. (In the Alexandrov topology, _{L}_ is not an open set, since any open set containing _L_ must also contain _B_ .) The assignment is expressed by the vector 



<!-- Start of picture text -->
a  = ( ℓ 1 , . . . , ℓn ) .<br><!-- End of picture text -->

Definition 11 for the consistency radius does not directly apply to this situation because _{L}_ on its own is not an open set. The smallest open set containing _{L}_ is _{L, B}_ , so we can ask for the assignment on _{L, B}_ that “best” extends _a_ to an assignment on _b_ . This “best” choice is an assignment with minimal consistency radius. We can reuse the calculation from above to reason that there is only one set of terms that correspond to the set _{L, B}_ , and that all of the other terms do not apply. Removing those irrelevant terms leaves, 



<!-- Start of picture text -->
cS ( a, {L, B} ) =  � |ℓn−m + i − bi| 2 1 /k .<br>� i =1 m � k/ 2  <br><!-- End of picture text -->

Notice that this is minimized precisely when we define 



<!-- Start of picture text -->
bi =  ℓn−m + i,<br><!-- End of picture text -->

35 

by simply re-using the receptor values from the left eye _as_ the values in the overlap. In fact, this is a section supported on _{L, B}_ . Moreover, we can ask for extensions of this new assignment to _{L, R, B}_ . Instead of completely determining _all_ of the values of ( _r_ 1 _, . . . , rn_ ) _∈S_ ( _R_ ) = R<sup>_n_</sup> , only the last _m_ values of such a vector will be determined. This means that the perceived image in the right eye that is most consistent with the model we have built partly contains a copy of the image from the left eye. Effectively, the consistency radius-minimizing assignments model the brain synthesizing a fictitious image in the right eye’s view. 

In a similar way, what if we were to have started with an assignment on _{L, R}_ instead of _{L}_ ? Although a little more tricky mathematically, this is perhaps more realistic than starting by assuming a value on _B_ . Again, the set _{L, R}_ is not open, but we can ask for the assignment with smallest consistency radius that extends into this open set. In essence, the problem is now a missing data problem, wherein we seek to find a way to extend the assignment to an assignment on _B_ that yields the smallest consistency radius. Namely, we will have to find the vector ( _b_ 1 _, . . . , bn_ ) (just the values in the overlap region) that solves<sup>4</sup> 



<!-- Start of picture text -->
argmin( b 1 ,...,bn ) cS ( a, {L, R, B} ) .<br><!-- End of picture text -->

If _k_ = 2, this problem has a standard solution, 



<!-- Start of picture text -->
bi = ℓn−m + i  + 2  rn−m + i ,<br><!-- End of picture text -->

which makes the consistency radius half the Euclidean distance between the two eye’s vectors, when restricted to the overlap. **Remark 3.** The term “consistency radius” is best read as “the radius of a ball centered on the assignment that cannot contain a section.” This is true (up to Lipschitz constants), and is established in [13]. 

## **8 Testing consistency as a hypothesis** 

We now are in a position to handle hypotheses concerning distributions. There are two possible strategies: to make a sheaf of distributions, or to put a distribution on assignments. We take the latter approach, since it is closer to what can be estimated from observational data. With this perspective, consistency radius is a test statistic for the data as a sample (assignment) from a null model (sheaf and assignment distribution). **Definition 12.** An _assignment distribution_ for a sheaf _S_ on ( _X, T_ ) is a probability measure on its space of assignments,<sup>�</sup> _U ∈T_<sup>_S_(</sup><sup>_U_).Givena</sup> sheaf _S_ of pseudometric spaces on ( _X, T_ ) and an assignment distribution _µ_ , the _consistency distribution_ is the probability of an assignment yielding a given consistency radius when the assignments are drawn from _µ_ . Concretely, the consistency distribution states that the probability that the consistency radius is within an interval ( _r_ 1 _, r_ 2) _⊆_ [0 _, ∞_ ), is given by 



<!-- Start of picture text -->
µ a ∈ � S ( U ) :  r 1 ≤ cS ( a, X )  ≤ r 2 .<br>� U ∈T �<br><!-- End of picture text -->

> 4The argmin function finds the arguments which minimize the specified expression. 

36 

If _a_ is an assignment to _S_ , its _p-value_ is the probability that the consistency radius would be at least as large as _cS_ ( _a, X_ ), under the model given by the assignment distribution _µ_ on the sheaf _S_ . 

The consistency distribution is stable, which ensures its usefulness as a tool. 

**Proposition 3.** _The consistency distribution is weakly continuously dependent upon the assignment distribution._ 

_Proof._ Category theorists will notice that the consistency distribution is the pushforward of _µ_ along the consistency radius function _c_ :<sup>�</sup> _U ∈T_<sup>_S_(</sup><sup>_U_)</sup><sup>_→_</sup> [0 _, ∞_ ). Lipschitz continuity of the consistency radius function is established in [15]. The “Portmanteau theorem” establishes that weak continuity for measures is preserved by pushforwards along a Lipschitz continuous function (standard, see [8] for example). 

As a warm-up to handle the binocular rivalry case, let us show that classical _χ_<sup>2</sup> test for the mean arises from a particular sheaf and assignment distribution. 

**Example 21.** (Goodness of fit test with consistency radius) Consider a single cospan of the form 



<!-- Start of picture text -->
A 1 · · · An<br>M<br><!-- End of picture text -->

The interpretation will be that the _Ai_ represent observations in a sample, and _M_ represents the mean _µ_ of the true distribution. We will also assume that we know the standard deviation _σ_ of the true distribution. We will use the sheaf diagram 



<!-- Start of picture text -->
R · · · R<br>R<br><!-- End of picture text -->

in which the arrows represent restrictions that are identity functions, _f_ ( _x_ ) = _x_ . 

We now need to define the assignment distribution. Write the set of assignments 



<!-- Start of picture text -->
( a 1 , . . . , an, m ) .<br><!-- End of picture text -->

Evidently, each of the _ai_ are independently distributed with mean _µ_ and standard deviation _σ_ . Now since we propose that the mean of the distribution is _µ_ , we should place all probability mass on _m_ = _µ_ , so that any assignment for which _m̸_ = _µ_ will have probability zero. 

If we choose the weight to be 1 _/σ_ in the _k_ = 2-norm consistency radius, this results in a consistency radius 



<!-- Start of picture text -->
c  (( a 1 , . . . , an, m  =  µ ) , {A 1 , . . . , An, M } )) = �� i =1 n � |ai −σ µ| �2 �1 / 2 .<br><!-- End of picture text -->



<!-- Start of picture text -->
37<br><!-- End of picture text -->

The square of this value is distributed according to the classical _χ_<sup>2</sup> distribution with _n_ degrees of freedom. 

Moreover, if _µ_ is not known, this corresponds to the situation where the assignment is supported only on _{A_ 1 _, . . . , An}_ . The minimizer of consistency radius for such an assignment recovers the sample mean 



<!-- Start of picture text -->
m  = n 1 � n ai.<br>i =1<br><!-- End of picture text -->

From this it is immediate that since the consistency radius is _χ_<sup>2</sup> distributed, the resulting _p_ -value is exactly the chance under the hypothesis built by this sheaf that the sample would have a consistency radius that large or larger. This is exactly the classical _χ_<sup>2</sup> goodness-of-fit test. 

Consistent with the theme throughout this chapter, since cospans test hypotheses, the _χ_<sup>2</sup> test appears as a single cospan. Now with the classical _χ_<sup>2</sup> test in hand, we return to the binocular rivalry case one final time. 

**Example 22.** (Overlapping vision _p_ -values) Recall the binocular rivalry examples from earlier in the chapter. Consider the overlapping vision sheaf (Example 13), namely 



<!-- Start of picture text -->
S ( L ) = R n S ( R ) = R n<br>S ( B ) = R m<br><!-- End of picture text -->

As noted many times in this chapter, the cospan yields the test for the hypothesis posed by the span, that the two eyes’ images agree on the overlap to form a unified image. To use Definition 12 to run this test, we need an assignment distribution. The set of assignments for this sheaf is given by 



<!-- Start of picture text -->
S ( L )  × S ( R )  × B = R n ×  R n ×  R m ,<br><!-- End of picture text -->

with elements 



<!-- Start of picture text -->
( ℓ 1 , . . . , ℓn, r 1 , . . . , rn, b 1 , . . . , bm ) .<br><!-- End of picture text -->

In principle, the assignment distribution can be any probability distribution over this set. But for most of these distributions, the resulting distribution of consistency radius would be uninformative. 

Instead, a much more informative choice is to consider a multivariate distributed Gaussian distribution centered on the subspace of sections. One can interpret this as meaning that we expect the typical assignment to be close to a section, where both eyes are seeing similar images. For purposes of discussion, let us suppose that each receptor is independent of the others, and that the variances of the distribution depend on the stalk only, and are block-wise identically distributed. To that end, suppose that the standard deviation of this noise is given by _σL_ , _σR_ , and _σB_ , respectively. 

Unlike the goodness of fit test with consistency radius (Example 21), where there was a fixed mean that applied to every sample, there is a dependency structure within the assignment distribution in this case. That 

38 

dependency is somewhat benign, and as a consequence, 



<!-- Start of picture text -->
m<br>dB ( S ( L → B ) a ( L ) , a ( B )) 2 = � |ℓn−m + i − bi| 2<br>i =1<br><!-- End of picture text -->

is a sum of squares of Gaussians with variance ( _σL_<sup>2+</sup><sup>_σ_</sup> _B_<sup>2),whichissome-</sup> times known as a generalized _χ_<sup>2</sup> distribution with _m_ degrees of freedom. When we write the square of the _k_ = 2-norm consistency distribution using this variance in the weight, 



<!-- Start of picture text -->
cS ( a, {L, R, B} ) 2 = � i =1 m � |ℓn−σmL 2 + + i −  σ B 2 bi| 2 + |rn− σR m 2 ++ i − σ B 2 bi| 2 � ,<br><!-- End of picture text -->

this is _χ_<sup>2</sup> distributed with 2 _m_ degrees of freedom. 

## **9 Future directions** 

### **9.1 Multiple sub-hypotheses** 

Sheaves with assignments extend classical multiple hypothesis testing, because there is a consistency radius (and hence a hypothesis test) for each open set. 

**Definition 13.** Given a significance level _α_ , _family-wise error rate (FWER)_ is the probability that at least one local consistency radius exceeds _α_ . 

Classical control of FWER for multiple hypotheses can once again be modeled by a sheaf on a cospan. 

**Example 23.** Consider the same sheaf _S_ as for the goodness of fit test with consistency radius example (Example 21) on the following graph 



<!-- Start of picture text -->
A 1 · · · An<br>M<br><!-- End of picture text -->

in which the stalks are 



<!-- Start of picture text -->
S ( M ) =  S ( A 1) =  · · ·  =  S ( An ) = R .<br><!-- End of picture text -->

For simplicity, suppose each of the restriction maps are identity functions, 



<!-- Start of picture text -->
S ( Ak → M )( x ) =  x.<br><!-- End of picture text -->

There are many open sets in the Alexandrov topology for this sheaf, but all of them are unions of sets of the form 



<!-- Start of picture text -->
{M }, {M, A 1 }, . . . , {M, An}.<br><!-- End of picture text -->

Each one of these ultimately will correspond to a consistency radius, and hence a hypothesis test. 

Choose an assignment distribution in which the stalk distributions on _A_ 1 through _An_ are all independent and identically distributed, and has a 

39 

point mass on _M_ , which is to say that the probability distribution function is 



<!-- Start of picture text -->
p ( a 1)  · · · p ( an ) if b  = 0<br>p ( a 1 , . . . , an, b ) =<br>0 otherwise.<br>�<br><!-- End of picture text -->

If we have an assignment ( _a_ 1 _, . . . , an, b_ ), its consistency radius on the open set _{M, Ak}_ is 

_cS_ (( _a_ 1 _, . . . , an, b_ ) _, {M, Ak}_ ) = _dM_ ( _S_ ( _Ak → B_ )( _a_ 1 _, . . . , an, b_ ) _, b_ ) = _|ak − b|._ 

However, notice that given the assignment distribution we chose, the probability that _b_ takes a value other than 0 is 0. Therefore, the consistency distribution for this open set has probability distribution function _p_ ( _|ak|_ ). 

Suppose now we select a significance threshold _α_ . The FWER is the probability that there is at least one open set _{M, AK }_ for which the consistency radius exceeds _α_ . 



<!-- Start of picture text -->
FWER  =1  − (1  − p ( |a 1 | > α ))  · · ·  (1  − p ( |an| < α ))<br>≈ ( p ( |a 1 | > α ) +  · · ·  +  p ( |an| > α ))<br>≈np ( |a 1 | > α ) .<br><!-- End of picture text -->

On the other hand, we can also write 



<!-- Start of picture text -->
n<br>FWER  =  p (max k =1 |ak| > α ) .<br><!-- End of picture text -->

Since the _∞_ -norm consistency radius is 



<!-- Start of picture text -->
n<br>cS (( a 1 , . . . , an, b ) , {M, A 1 , . . . , An} ) = max k =1 |ak|,<br><!-- End of picture text -->

this means that the global consistency radius exceeds _α_ whenever any _|ak| > α_ . 

Notice that 



<!-- Start of picture text -->
FWER ≈ ( p ( |a 1 | > α ) +  · · ·  +  p ( |an| > α ))<br><!-- End of picture text -->

is the classical _Bonferroni approximation_ used in multiple hypothesis testing. Example 23 establishes that _consistency radius generalizes the Bonferroni approximation_ for multiple hypotheses. Moreover, 

1. The local consistency radii give each test in the multiple hypothesis testing framework, and 

2. The _∞_ -norm global consistency distribution measures the FWER. 

If the sheaf in Example 23 has general linear restriction maps, the assignment distribution is independent across stalks, but now the stalk on the central node has a general distribution, then we recover Bonferroni’s approximation for FWER only when we condition upon the central node’s stalk. This is an expression of Judea Pearl’s “collider.” 

Moreover, the diagrammatic nature of sheaves allows you to design more subtle dependencies into the null model. If we consider a sheaf on 



<!-- Start of picture text -->
An · · · A 3 A 2 A 1<br><!-- End of picture text -->

40 

with linear restriction maps and independent stalks, the consistency radii on successively larger open sets _{A_ 1 _}_ , _{A_ 1 _, A_ 2 _}_ , _. . ._ are monotonically increasing. Therefore, even though FWER is not well approximated by a sum of probabilities, because there is dependence between the consistency distributions, the global consistency radius still measures the FWER. In short, the set of tests against consistency radius admits considerable flexibility, much of it yet unexplored. 

### **9.2 Building informative null models** 

Consistency radius measures the amount of disagreement between model and observations, while the _consistency filtration_ [15], which lists the open sets on which consistency radius is below a specified amount, localizes the disagreement to specific open sets. 

The consistency filtration appears to play the role of a generalized confidence interval. When you pick a significance level, this sets a consistency filtration level, and thereby selects where the the sheaf and assignment are or are not fitting. The consistency filtration presents a chain of acceptance regions for a single inferential problem (the entire sheaf and the assignment to it). 

Of course, if you want tests to be informative, the null distribution needs to have enough entropy. This in principle exists. 

**Proposition 4.** _Given a sheaf of finite pseudometric spaces on a finite partially ordered set with continuous restriction maps, there is a distribution on assignments such that the distribution of global consistency radius has maximum entropy._ 

We might be able to lift one or more of the finiteness assumptions. Moreover, the distance between the maximum entropy distribution and the actual assignment distribution is a measure of how easy the model is to test. 

_Proof._ Since the base space of the sheaf is finite, and the stalks are also finite, the space of probability distributions on assignments is given by a closed finite dimensional simplex. This is hence also compact, because the simplex is bounded. Since the restriction maps are continuous, so is the consistency radius [15, Thm. 1]. The space of distributions of consistency radius is the pushforward of the assignment distribution along the consistency radius function. The entropy of the distribution is furthermore a continuous function of this pushforward distribution. Therefore, the function taking a probability distribution on assignments to its entropy is continuous, hence it attains a maximum on its (compact) domain. 

## **10 Conclusion** 

In this chapter, we have built a tower of increasing consistency constraints for models, summarized in Table 1. Each new assumption becomes a fulcrum for additional inferential leverage: 

- Directed graphs yield the ability to exclude impossible dependencies, 

41 

- Topology identifies admissible comparisons, 

- Sheaves enforce compatibility between state variables, 

- Continuity ensures stability of predictions, 

- Consistency radius yields a quantitative goodness of fit, and 

- The consistency distribution provides rigorous hypothesis testing. 

We have demonstrated how these work on a variety of examples, carrying forth the idea that models require a notion of internal consistency, and that they can be tested against observational data systematically. 

## **Acknowledgments** 

This is a preprint of the following chapter: Dietz, Robinson, “Statistical Sheaf Modeling Methods for Measuring Qualia Structures”, to published in _Qualia Structure_ , edited by Naotsugu Tsuchiya, Masafumi Oizumi, Yusuke Moriguchi, and Makiko Yamada, published by Springer Nature. It is the version of the author’s manuscript prior to acceptance for publication and has not undergone editorial and/or peer review on behalf of the Publisher (where applicable). 

This article is based upon work supported by the Office of Naval Research (ONR) under Contract No. N00014-25-1-2546. Any opinions, findings and conclusions or recommendations expressed in this article are those of the authors and do not necessarily reflect the views of ONR. 

## **AI Disclosure** 

Microsoft Copilot was consulted for editorial and structural suggestions during the writing of this chapter, and for suggesting standard references for facts already well known to the authors. The text and mathematical content was written entirely by the authors. No AI was used in producing mathematical content. 

## **References** 

- [1] Jonathan Barmak. _Algebraic Topology of Finite Topological Spaces and Applications_ . Springer, 2011. 

- [2] National Transportation Safety Board. Hull failure of submersible Titan. _NTSB Investigations_ , 2025. 

- [3] Oakyoon Cha, Randolph Blake, and Sang Chul Chong. Composite binocular perception from dichoptic stimulus arrays with similar ensemble information. _Scientific Reports_ , 8(8263), 2018. 

- [4] J. Curry. Sheaves, cosheaves and applications, `arxiv:1303.3255` . 2013. 

- [5] M. R. Garey, D. S. Johnson, and L. Stockmeyer. Some simplified NPcomplete problems. In _STOC ’74: Proceedings of the sixth annual ACM symposium on Theory of computing_ , 1974. 

42 

- [6] United States Coast Guard. Joint search continues for missing submersible, Titan (press release), June 2023. 

- [7] Cliff A. Joslyn, Lauren Charles, Chris DePerno, Nicholas Gould, Kathleen Nowak, Brenda Praggastis, Emilie Purvine, Michael Robinson, Jennifer Strules, and Paul Whitney. A sheaf theoretical approach to uncertainty quantification of heterogeneous geolocation information. _Sensors_ , 20(12), 2020. 

- [8] Achim Klenke. _Probability Theory_ . Springer-Verlag, 2006. 

- [9] Ilona Kov´acs, Thomas V. Papathomas, Ming Yang, and Akos<sup>´</sup> Feh´er. When the brain changes its mind: interocular grouping during binocular rivalry. _Proceedings of the National Academy of Sciences_ , 93:15508–15511, 1996. 

- [10] Erwin Kreyszig. _Advanced Engineering Mathematics_ . John Wiley & Sons, 10 edition, 2011. 

- [11] Sang-Hun Lee and Randolph Blake. A fresh look at interocular grouping during binocular rivalry. _Vision Research_ , 44:983–991, 2004. 

- [12] Judea Pearl and Dana Mackenzie. _The Book of Why: The New Science of Cause and Effect_ . Basic Books, 2018. 

- [13] Michael Robinson. Sheaves are the canonical datastructure for information integration. _Information Fusion_ , 36:208–224, 2017. 

- [14] Michael Robinson. Hunting for foxes with sheaves. _AMS Notices_ , 66(5):661–676, May 2019. 

- [15] Michael Robinson. Assignments to sheaves of pseudometric spaces. _Compositionality_ , 2(2), 2020. 

- [16] Michael Robinson, Michael L. Szulczewski, and James T. Thorson. Analyzing the topological structure of composite dynamical systems. `arxiv:2511.04603` , November 2025. 

43 


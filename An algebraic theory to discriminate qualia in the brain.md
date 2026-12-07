# **Title: An algebraic theory to discriminate qualia in the brain** 

## **Yoshiyuki Ohmura**<sup>***1**</sup> **, Wataru Shimaya**<sup>**1**</sup> **& Yasuo Kuniyoshi**<sup>**1**</sup> 

> 1 _Department of Mechano-Informatics, Graduate School of Information Science and Technology, The University of Tokyo, Tokyo 113-8656, Japan_ 

Email: {ohmura, shimaya, kuniyosh}@isi.imi.i.u-tokyo.ac.jp 

**Corresponding author:** Yoshiyuki Ohmura, 

Department of Mechano-Informatics, Graduate School of Information Science and Technology, The University of Tokyo, 7-3-1 Hongo, Bunkyo-ku, Tokyo, Japan, 113-8656 Phone: +81-3-5841-6339 Email: ohmura@isi.imi.i.u-tokyo.ac.jp 

**Preprint server:** <u>https://doi.org/10.48550/arXiv.2306.00239</u> 

## **Abstract** 

**The mind-brain problem is to bridge relations between in higher-level mental events and in lower-level neural events. To address this, some mathematical models have been proposed to explain how the brain can represent the discriminative structure of qualia, but they remain unresolved due to a lack of validation methods. To understand the qualia discrimination mechanism, we need to ask how the brain autonomously develops such a mathematical structure using the constructive approach. In unsupervised representation learning, independence between axes is generally used to constrain the latent vector but independence between axes cannot explain qualia type discrimination because independent axes cannot distinguish between inter-qualia type independence (e.g., vision and touch) and intra-qualia type independence (e.g., green and red). We hypothesised that inter-axis independence must be weakened in order to discriminate qualia types. To solve the problem, we formulate an algebraic independence to link it to the other-qualia-type invariant transformations, whose transformation value is a vector space rather than a scalar. In addition, we show that a brain model that learns to satisfy the algebraic independence between neural networks separates metric spaces corresponding to qualia types. Learning algebraic independence is a general method for constructing independent metric spaces without constraining the axes in each space to be independent.** 

## **Introduction** 

How can the brain discriminate different qualities of perception (qualia)? In neuroscience, differences in qualia are reduced to the differences in different domains such as brain region and pathway (Müller 2017), attractor in dynamics (Freemann 1987), information processing (Jackendoff 1987) and sensorymotor loop (O’Regan and Noё 2001). These reductions only provide the correlations between two domains, they cannot explain the mechanism to discriminate qualia in the brain. A mathematical formulation to explain the differences in the qualia is essential to understand such a mechanism. The best formulation of the structure of qualia is currently under debate (Stanley 1999; Fekete and Edelman 2011; Yoshimi 2011; Prentner 2019; Northoff _et al._ 2019; Signorelli _et al._ 2021). These studies aimed to provide a mathematical account of the structure of similarities and differences in qualia, but the best is not established due to a lack of testing or comparison methods (Shalmers 1996; Seth and Bayne 2022; Del Pin _et al._ 2021; Browning and Veit 2020; Pinto and Stein 2021). A speculative account of the properties of qualia is not sufficient to test the theories. To clarify the mechanism that discriminates qualia in the brain, we need to ask how the brain autonomously develops such a mathematical structure. Unsupervised learning is necessary because the subjective perception must be explained by one’s own ability (Fekete and Edelman 2011; Piaget 1950; Husserl 1958; Graziano 2022) rather than by the derivatives from the outside (Searle 1980). Using a constructive method (Kuniyoshi 2018; Chrisley 2008; Clowes and Seth 2008; Seth 2009) to reproduce the development of the structure of qualia provides an opportunity for testing. However, qualia discrimination cannot currently be achieved by fully unsupervised learning (Fumero _et al._ 2021). Furthermore, evolutionary learning cannot currently explain how the subjective perception represents the properties of physical object models because it is tuned to fitness rather than truth in world model (Prakash _et al._ 2020). 

We considered that different qualia types have different corresponding metric spaces, because it is difficult to judge the similarity between qualia of different types, but it is possible within the same type (Jackendoff 1987; O’Regan and Noё 2001). For example, we can notice that the experience of red is more similar to the experience of pink than to that of black (O’Regan and Noё 2001). But we cannot judge whether the experience of red is more like the experience of a triangle than that of a square. Furthermore, the absolute values of colour, shape, size or position in experience are not comparable inter-individuals or inter-species (Nagel 1974; Kleiner 2020), although their relative values can be compared through verbal reports or behavioural responses. These properties suggest that different types of qualia have different corresponding metric spaces in each individual. The remaining issue is how to formulate differences between metric spaces that can explain the natural distinction between qualia. 

In this study, we show that the brain can autonomously construct different metric spaces corresponding to each qualia type by learning to satisfy an algebraic independence (Simpson 2018) between neural 

## network modules. 

## **_Why focus on algebra between neural networks?_** 

Descartes argued that the mind is not matter. Current neuroscientists believe that the mind is caused by the brain. The problem is to clarify how the mind, which cannot be reduced to the brain and its activity, has unique causal power over the brain (Sperry 1987; Van Gulick 2001; Chalmers 2006; Campbell 1974) without any additional matter other than the brain. To solve this problem, we focus on the macro-micro hierarchy (Simon 1977): the macro-components consist of micro-elements, and they don’t need any additional matter other than the micro-elements. In the brain, the macrocomponents are neural networks (i.e. functions). Then a relationship between the macro-components is an algebra that cannot be reduced to the law of the micro-elements. We hypothesised that an algebra between neural networks can change the activity of neurons. We noticed that learning algebra between neural networks is a mathematical formulation of the downward causation (Campbell 1974; Sperry 1987; Van Gulick 2001; Chalmers 2006). To our knowledge, only Piaget focused on developmental change in algebraic structure of intelligence (Piaget 1950). Dualism of algebra and matter opens up the possibility of a causal mechanism from the mind to the body. 

## **_A functional role of the downward causation from algebra to the brain_** 

What is the functional role of the downward causation from algebra to the brain? We focused on the algebraic independence (Simpson 2018) which is a generalization of several mathematical independences including orthogonality and stochastic independence because Stanley argued that a new definition of orthogonality is required to represent qualia space mathematically (Stanley 1999). In representation learning (Fumero _et al._ 2021; Higgins _et al._ 2017; Comon 1994), independence between axes rather than spaces is often used to constrain the latent vector, but the constraint cannot account for qualia type discrimination because independence between axes cannot distinguish between inter-qualia type independence (e.g., vision and sound) and intra-qualia type independence (e.g., red and green). To discriminate qualia type, independence between metric spaces whose axes are not mutually independent has to be defined. 

The independence between the axes can be interpreted as an invariant transformation of a scalar transformation parameter. The invariant transformation is a natural formulation of the permanence of perception (Pitts and McCulloch 1947; Cassirer 1944; Hoffman 1966) and it is used for the theory of pattern recognition (Otsu 1986) and the representation learning (Higgins _et al._ 2018). For example, shape qualia are invariant to position and rotation transformations. And the scalar parameter invariant transformation is an intuitive interpretation of orthogonality. 

In this article, we show that the algebraic independence between transformations is the minimum condition to define a generalized invariant transformation of a vector transformation parameter. In 

addition, the vector transformation parameter can be interpreted as a metric space corresponding to each qualia type. 

**_The invariant transformation equation satisfies an algebraic independence structure_** 

The algebraic independence structure in category theory (Simpson 2018) is a generalization of several independences in mathematics including the stochastic independence used in representation learning (Fumero _et al._ 2021; Higgins _et al._ 2017). Here, based on this algebraic independence, we newly formulate an algebraic independence between transformations to show a connection to the invariant transformation equation. In the formulation, we limit the number of transformations to two for simplicity, but a formulation allowing arbitrary number of transformations can be extended from the present formulation (Supplementary Information). 

We define observation space as a countable set 𝑆 of ℝ<sup>𝑁</sup> . Let a relationship between two points X, Y ∈𝑆  be denoted as Y = 𝐹0(𝝀0)𝐹1(𝝀1)[X] , where 𝐹0  and 𝐹1  are transformations (functions whose input and output dimensions are the same) and 𝝀0 ∈ℝ<sup>𝑛0</sup> and 𝝀1 ∈ℝ<sup>𝑛1</sup> are transformation parameters. Both transformation parameters are vector spaces. If the two transformations, 𝐹0(𝝀0) and 𝐹1(𝝀1), satisfy the following conditions, they are algebraically independent. 

Condition 1 is the existence of unit element, ∃𝝀0𝐼 :𝐹0(𝝀𝐼0) = 𝐼 and ∃𝝀1𝐼 : 𝐹1(𝝀1𝐼 ) = 𝐼, where 𝐼 is the identity transformation. Hereafter, the unit transformation parameters will be denoted as 𝟎. From condition 1, we have an invariant condition of the transformation such as ∀𝝀0: 𝐹0(𝝀0)𝐹0(𝟎) = 𝐹0(𝝀0). 

Condition 2 is the commutativity, 𝐹0(𝝀0)𝐹1(𝝀1) = 𝐹1(𝝀1)𝐹0(𝝀0). From condition 2, the unique 

composition of two transformations, Y, can be obtained from X and transformation parameters, 𝝀0 and 𝝀1. 

Condition 3 is the uniqueness of transformation parameters. Y = 𝐹0(𝝀0)𝐹1(𝝀1)[X] = 𝐹1(𝝀1)𝐹0(𝝀0)[X] = Φ(𝝀0, 𝝀1,X), where Φ is an bijective function. In other words, the 

transformation parameters 𝝀0 and 𝝀1 are uniquely determined from X and Y. 

When we change the transformation parameter 𝝀0 to 𝝀0′ , we uniquely obtain Y′ = Φ(𝝀′0 ,𝝀1, X). Therefore, the transformation 𝐹0 is a 𝝀1-invariant transformation. Similarly, the transformation 𝐹1 is a 𝝀0-invariant transformation. Thus, the algebraic independence between transformations defines the invariant transformation equation. 

## **_Projection to multiple metric spaces_** 

We constructed a projection from the distance between X and Y to two norms ‖𝝀0‖ and ‖𝝀1‖ . Therefore, the points, X and Y, project to two latent spaces, 𝑄0 ⊂ℝ<sup>𝑛0</sup> and 𝑄1 ⊂ℝ<sup>𝑛1</sup> , respectively. Then, we defined the transformation parameters, 𝝀0  and 𝝀1 , by subtraction of latent vectors corresponding to X and Y. So, we used a familiar encoder-decoder model in representation learning (Fumero _et al._ 2021; Higgins _et al._ 2017). Both encoder and decoder are often implemented using neural networks. Theorem 1 provides the conditions to satisfy the algebraic independence between transformations, 𝐹0 and 𝐹1, when the corresponding transformations projected in the latent space, 𝑓0 and 𝑓1, satisfy the algebraic independence. 

## **Theorem 1 (projection of transformations)** 

Given 𝐹0(𝝀0) = 𝐺𝑁𝑓0(𝝀0)𝐺𝑃 and 𝐹1(𝝀1) = 𝐺𝑁𝑓1(𝝀1)𝐺𝑃 , where 𝐺𝑃 is an encoder and 𝐺𝑁 is an bijective decoder. If transformations, 𝑓0  and 𝑓1 , in the latent spaces satisfy the algebraic independence and the following 𝐺𝑃 −𝐹  commutativity holds, then the corresponding transformations, 𝐹0 and 𝐹1, also satisfy the algebraic independence. 

𝐺𝑃 −𝐹 commutativity: 



<!-- Start of picture text -->
𝐺𝑃𝐹0(𝝀0)[X] = 𝐺𝑃𝐺𝑁𝑓0(𝝀0)𝐺𝑃[X] = 𝑓0(𝝀0)𝐺𝑃[X]<br>𝐺𝑃𝐹1(𝝀1)[X] = 𝐺𝑃𝐺𝑁𝑓1(𝝀1)𝐺𝑃[X] = 𝑓1(𝝀1)𝐺𝑃[X]<br><!-- End of picture text -->

## **Proof** 

Commutativity is obtained from the 𝐺𝑃 −𝐹 commutativity and the above definitions as follows: 

𝐹0(𝝀0)𝐹1(𝝀1)[X] = 𝐺𝑁𝑓0(𝝀0)𝐺𝑃𝐺𝑁𝑓1(𝝀1)𝐺𝑃[X] = 𝐺𝑁𝑓0(𝝀0)𝑓1(𝝀1)𝐺𝑃[X] = 𝐺𝑁𝑓1(𝝀1)𝑓0(𝝀0)𝐺𝑃[X] 



<!-- Start of picture text -->
= 𝐺𝑁𝑓1(𝝀1)𝐺𝑃𝐺𝑁𝑓0(𝝀0)𝐺𝑃[X] = 𝐹1(𝝀1)𝐹0(𝝀0)[X]<br><!-- End of picture text -->

Similarly, the existence of unit element is obtained because 𝑓0 and 𝑓1 satisfy the condition 1 for algebraic independence: 



<!-- Start of picture text -->
𝐹0(𝟎)𝐹1(𝝀1)[X] = 𝐺𝑁𝑓0(𝟎)𝐺𝑃𝐺𝑁𝑓1(𝝀1)𝐺𝑃[X] = 𝐺𝑁𝐺𝑃𝐺𝑁𝑓1(𝝀1)𝐺𝑃[X] = 𝐺𝑁𝑓1(𝝀1)𝐺𝑃[X]<br>= 𝐹1(𝝀1)[X]<br><!-- End of picture text -->



<!-- Start of picture text -->
𝐹1(𝟎)𝐹0(𝝀0)[X] = 𝐺𝑁𝑓1(𝟎)𝐺𝑃𝐺𝑁𝑓0(𝝀0)𝐺𝑃[X] = 𝐺𝑁𝐺𝑃𝐺𝑁𝑓0(𝝀0)𝐺𝑃[X] = 𝐺𝑁𝑓0(𝝀0)𝐺𝑃X<br><!-- End of picture text -->



<!-- Start of picture text -->
= 𝐹0(𝝀0)[X]<br><!-- End of picture text -->

The uniqueness of the transformation parameters is obtained from the 𝐺𝑃 −𝐹 commutativity and the above definitions as follows: 

If we defined the bijective function 𝜑 as 𝜑(𝝀0,𝝀1, X) = 𝑓0(𝝀0)𝑓1(𝝀1)𝐺𝑃[X], then Φ(𝝀0, 𝝀1,X) = 𝐹0(𝝀0)𝐹1(𝝀1)[X] = 𝐺𝑁𝑓0(𝝀0)𝐺𝑃𝐺𝑁𝑓1(𝝀1)𝐺𝑃[X] = 𝐺𝑁𝑓0(𝝀0)𝑓1(𝝀1)𝐺𝑃[X] = 𝐺𝑁𝜑(𝝀0, 𝝀1, X), where Φ is the bijective function because both 𝐺𝑁 and 𝜑 are bijective. This way we obtained the desired result. 

Next, we designed the transformations in the latent space that would allow the algebraic independence to hold. We defined the latent vectors 𝐱 and 𝐲 on ℝ<sup>𝑛0+𝑛1</sup> as follows: 



<!-- Start of picture text -->
𝐱= (𝒙0, 𝒙1) = (𝐺𝑃0[X],𝐺𝑃1[X]) = 𝐺𝑃[X]<br><!-- End of picture text -->



<!-- Start of picture text -->
𝐲= (𝒚0,𝒚1) = (𝐺𝑃0[Y], 𝐺𝑃1[Y]) = 𝐺𝑃[Y]<br><!-- End of picture text -->



<!-- Start of picture text -->
𝒙0,𝒚0 ∈𝑄0<br><!-- End of picture text -->



<!-- Start of picture text -->
𝒙1,𝒚1 ∈𝑄1<br><!-- End of picture text -->

Consider the transformations 𝑓0(𝝀0): 𝒙0 →𝒚0 and 𝑓1(𝝀1): 𝒙1 →𝒚1, which are transformations on different latent spaces. These transformations satisfy the algebraic independence. Then, the 𝐺𝑃 −𝐹 commutativity can be rewritten as (𝒚′0 ,𝒙1′ ) ≝𝐺𝑃𝐺𝑁(𝒚0, 𝒙1) = (𝒚0,𝒙1)  and (𝒙′0 , 𝒚1′ ) ≝ 𝐺𝑃𝐺𝑁(𝒙0,𝒚1) = (𝒙0, 𝒚1)  because 𝑓0(𝝀0)𝐺𝑃[X] = (𝒚0, 𝒙1)  and 𝑓1(𝝀1)𝐺𝑃[X] = (𝒙0,𝒚1)  by definitions. 

To reconstruct the observation Y from the latent vectors, Y = 𝐺𝑁(𝒚0, 𝒚1) needs to be maintained. Combining the reconstruction condition and 𝐺𝑃 −𝐹 commutativity, we obtain the following loss functions, ‖Y −𝐺𝑁(𝒚0, 𝒚1′ )‖ and ‖Y −𝐺𝑁(𝒚′0 ,𝒚1)‖ . Figure 1 shows a summary of our encoderdecoder model. If Y = 𝐺𝑁(𝒚0, 𝒚1′ ) = 𝐺𝑁(𝒚0′ ,𝒚1) , then 𝒚0 = 𝒚′0  and 𝒚1 = 𝒚1′ in the 𝐺𝑃 −𝐹 commutativity hold because 𝐺𝑁 is the bijective function. The same is true for X. After 𝐺𝑃 and 𝐺𝑁 learning to satisfy the loss function, we obtained two distances between X and Y from the projections as follows: 



<!-- Start of picture text -->
‖𝑌−𝑋‖0 ≝‖𝐺𝑃0Y −𝐺𝑃0X‖ = ‖𝒚0 −𝒙0‖<br><!-- End of picture text -->



<!-- Start of picture text -->
‖𝑌−𝑋‖1 ≝‖𝐺𝑃1Y −𝐺𝑃1X‖ = ‖𝒚1 −𝒙1‖<br><!-- End of picture text -->

In this theory, both transformations, 𝑓0 and 𝑓1 , in the latent spaces are maps between two latent vectors projected from the countable set 𝑆. Therefore, the transformations are neither a continuous group nor the Lie group of a scalar transformation parameter, which are often used in invariant transformation theories (Hoffman 1966; Otsu 1986). 

In representation learning, all axes in the latent vector are often constrained to be mutually orthogonal or stochastically independent. However, this constraint cannot account for qualia type discrimination. Therefore, the constraint has to be weakened from between axes to between spaces, and the axes of the spaces should not be constrained to be independent. 



Figure 1: Information flow. The network consists of two networks, 𝐺𝑃 and 𝐺𝑁 , where 𝐺𝑃 is an encoder from sensory input to latent space and 𝐺𝑁 is a decoder from latent space to sensory input. Transformations 𝑓0 and 𝑓1 in the latent space transform the latent vector x into the latent vector y. 

## **_Embedding into the neural network model_** 

We verified that the brain model which would learn the algebraic independence structure between neural networks could represent the invariant transformation between sensory information and construct multiple metric spaces. We assumed 𝐺𝑃0, 𝐺𝑃1 and 𝐺𝑁 in the above formulation were neural networks with network parameters trained to satisfy the 𝐺𝑃 −𝐹 commutativity. Then, we used the globally injective ReLU network (Puthawala _et al._ 2022) for the bijective function, 𝐺𝑁. To satisfy the 𝐺𝑃 −𝐹 commutativity, we used the following loss function; ‖Y −𝐺𝑁(𝒚0,𝒚1′ )‖ + ‖Y −𝐺𝑁(𝒚′0 ,𝒚1)‖, where 𝐹0𝐹1X ≝𝐺𝑁(𝒚0,𝒚1′ ) = 𝐺𝑁(𝐺𝑃0Y,𝐺𝑃1𝐺𝑁(𝐺𝑃0X,𝐺𝑃1Y)) and 𝐹1𝐹0X ≝𝐺𝑁(𝒚′0 ,𝒚1) = 𝐺𝑁(𝐺𝑃0𝐺𝑁(𝐺𝑃0Y, 𝐺𝑃1X), 𝐺𝑃1Y). 

## **Methods** 

## **_Dataset_** 

Dataset consists of 26 alphabets with 12 fonts and 7 colours. Image size is 3 channels × 32 pixels × 32 pixels. The background color is black, (0,0,0) in (R, G, B).  Seven colors of alphabets consist of (0, 0, 1), (0, 1, 0), …, (1, 1, 1). Two images are randomly sampled to make pairs of (X, Y). To increase the variety of colours, a random value from 0.2 to 1 was multiplied to the colour channels. 

## **_Network structures_** 

## 𝐺𝑃0, 𝐺𝑃1: 

The input image is convolved using three Convolutional Neural Networks (CNN) (Krizhevsky _et al._ 2012) whose kernel size is 4, stride is 2 and padding is 1 without bias and two linear layers follow. We used ReLU function for activation function. The channels of the convolution layers were 128, 256 and 512. The output dimensions of the linear layers were 4096 and 32. The dimension of both latent vectors were 32. 

## 𝐺𝑁: 

To realize bijective function, we used Globally Injective ReLU Network (Puthawala _et al._ 2022). The input was tuple of two latent vectors (𝒙0,𝒙1). The network consists successively of three linear layers without bias and three Transposed Convolution layers whose kernel size is 4, stride is 2, and padding is 1 without bias and final layer is invertible Conv1x1 layer (Lin et al. 2014; Kigma and Dhariwal 2018). The output channels of linear layers were 128, 1024 and 4096. The Globally Injective ReLU 𝑛𝑜𝑢𝑡 2 linear layer is defined by (Q, −Q, W, −W), where Q ∈𝑅<sup>𝑛𝑖𝑛×𝑛𝑖𝑛</sup> and W ∈𝑅 ~~−~~ 𝑛𝑖𝑛×𝑛𝑖𝑛, nin is the dimension of input channel and 𝑛𝑜𝑢𝑡 is the dimension of output channel. Q is constrained to the orthogonal matrix using Trivialization method (Lezcano-Casado 2019). 

In the Transposed Convolution layer, when convolution matrix is denoted by C whose input is (𝑐ℎ𝑖𝑛, 𝑤𝑖𝑑𝑡ℎ, ℎ𝑒𝑖𝑔ℎ𝑡)-size tensor and output is (𝑐ℎ𝑖𝑛/4,width ∗2, height ∗2)-size tensor, the layer 

is defined by (C, −C). Output of Conv1x1 layer was divided into two outputs at channels. The first output is image output with (3, width, height). The second output N with (ch −3, width, height) learns to approach to 0 by the following auxiliary loss, where ch is the order of square matrix in the weight of Conv1x1 layer. To avoid the weight of Conv1x1 converging to 0, we used the modified weight normalization (Salimans and Kingma 2016; Hoffer _et al._ 2018) whose norm of weigh in each output was fixed to initial value, for the last Conv1x1 layer. We set the ch to 32. We used the same network configuration using different initialization for comparisons. 

## **_Loss functions_** 

Let points X and Y on observation space S ∈ℝ<sup>𝑁</sup> . The latent vectors are calculated by two independent encoders, 𝐺𝑃0 and 𝐺𝑃1 as follows. 



<!-- Start of picture text -->
(𝒙0, 𝒙1) = (𝐺𝑃0X, 𝐺𝑃1X)<br><!-- End of picture text -->



<!-- Start of picture text -->
(𝒚0, 𝒚1) = (𝐺𝑃0Y, 𝐺𝑃1Y)<br><!-- End of picture text -->

Using the single-transformation images, (𝐹0X, 𝑁0) = 𝐺𝑁(𝒚0, 𝒙1) and (𝐹1X, 𝑁1) = 𝐺𝑁(𝒙0,𝒚1) , we calculated the latent vectors of the constructed single-transformation images as follows. 



<!-- Start of picture text -->
𝒚′0 = 𝐺𝑃0𝐹0X<br><!-- End of picture text -->



<!-- Start of picture text -->
𝒚1′ = 𝐺𝑃1𝐹1X<br><!-- End of picture text -->

Finally, we calculated the reconstruction images as follows. 



<!-- Start of picture text -->
(𝐹1𝐹0X, 𝑁10) = 𝐺𝑁(𝒚0, 𝒚1′ )<br>(𝐹0𝐹1X, 𝑁01) = 𝐺𝑁(𝒚′0 , 𝒚1)<br><!-- End of picture text -->

We defined the auxiliary loss as auxloss = ‖𝑁10‖ + ‖𝑁01‖. 

We defined the loss function as loss = ‖Y −𝐹1𝐹0𝑋‖ + 𝛼‖𝑌−𝐹0𝐹1𝑋‖ + β ∗auxloss, where α and β are hyper parameters. We set α to 1 in typical condition and to 0 in ablation condition. We set β to 0.01(see also Supplementary Materials). 

## **_Training_** 

We used RAdam (Liu _et al._ 2020) for optimization. The learning rate was 1e-4 and batch size was 128. We used CUDA 11.4, PyTorch 1.10.0 (Paszke _et al._ 2019) and Nvidia RTX3080Ti for training. Training epochs were 400 for comparison experiments or 1000 for other experiments. 

## **_Evaluation_** 

**Colour invariance** : Each channel in the single-transformation images, 𝐹0X and 𝐹1X are binarized by threshold 𝜏𝑐. We set 𝜏𝑐=0.1. As a result, the binarized images have eight colors (0, 0, 0), (0, 0, 1), …, (1, 1, 1). We defined the most frequent colour except background colour (0, 0, 0) as letter colour. We calculate the inner product of normalized vectors between the letter colour of X and that of 𝐹0X or 𝐹1X. We define the mean of the results in the batch as color invariance. The color invariance is close to 1 when the transformation result does not change the color of input image. We set batch size 

## to 128. 

**Shape invariance** : The single-transformation images, 𝐹0X and 𝐹1X are binarized by threshold 𝜏𝑠. We set 𝜏𝑠=0.1. We define the mean of the inner product of normalized vectors in the batch between the binarized image of input X and the binarized image of 𝐹0X or 𝐹1X as shape invariance. The shape invariance is close to 1 when the transformation result does not change the shape of input image. **Invariance** : We define a transformation with lower colour invariance than another transformation as shape transformation. And we define a transformation with lower shape invariance than another transformation as colour transformation. We define invariance as the mean of a colour invariance of the shape transformation and a shape invariance of the colour transformation. 

## **Results** 

Our training dataset consisted of 26 alphabets with 12 fonts and seven colours. Data X and Y were randomly sampled from this dataset. To increase the variety of colours, a random value was multiplied by the colour channels of the sampled data. We obtained two images, 𝐹0X and 𝐹1X , which were defined as follows: 



<!-- Start of picture text -->
𝐹0X = 𝐺𝑁(𝐺𝑃0Y,𝐺𝑃1X)<br>𝐹1X = 𝐺𝑁(𝐺𝑃0X,𝐺𝑃1Y)<br><!-- End of picture text -->

These images are the result of a single-transformation applied to the input. These are expected to be single qualia-type transformations as a result of learning. 

With training, two images, 𝐹0X and 𝐹1X, became which a colour-only transformation or a shape-only transformation. We observed that the colour-only transformation changes only hue without changing the contrast (Fig. 2a). 

In the ablation condition which learns only a reconstruction loss ‖Y −𝐹1𝐹0X‖, single-transformations could hardly become single qualia transformations. Only seven of 100 trials learned the single qualiatype transformations. Thirty-four out of 100 trials learned an all-qualia transformation and an identity function (Fig. 2b). In these cases, the both reconstruction images, 𝐹0𝐹1X and 𝐹1𝐹0X, converged to Y (Fig. 2b). Fifty-two out of 100 trials learned a collapsed single-transformation that could not reconstruct the shape of the input image (Fig. 2c). In these cases, 𝐹0𝐹1X could not converge to Y. We evaluated the colour-invariance and shape invariance of the single-transformation (Fig. 2d-f). The invariance during training reflects the timeline of single-transformation learning (Fig. 2a-c). The invariance, which corresponds to the mean of the colour-invariance of the shape transformation and the shape invariance of the colour transformation, significantly differed between the control condition and the ablation condition after training (Fig2. g, Mann–Whitney U = 177, n = 100, P < 5 × 10<sup>−32</sup> , two-tailed). Similarly, the 𝐺𝑃 −𝐹 commutativity loss after training significantly differed between conditions (Fig2. h, Mann–Whitney U = 8273, n = 100, P < 2 × 10<sup>−15</sup> , two-tailed). Thus, 𝐺𝑃 −𝐹 commutativity learning is required to stably categorize the colour and shape transformation. 



Figure 2: A brief timeline of algebraic independence learning. a, A result with commutative learning. 𝐹0X converged to the shape transformation. 𝐹1X converged to the color transformation. **b** , A typical example of an ablation study. Both colour and shape transformation were conducted by only by 𝐹1X. **c** , Another example of an ablation study. Both single-transformations collapsed. **d** Learning changes in invariance in the control condition. **e, f** Same changes in the ablation condition. Blue, colour invariance of 𝐹0X; red, colour invariance of 𝐹1X; magenta, shape invariance of 𝐹0X; and cyan, shape invariance of 𝐹1X. **g** , Median invariances in control and ablation were 0.92 and 0.37; the distributions in the two groups differed significantly (Mann–Whitney U = 177, n = 100, P < 5 × 10<sup>−32</sup> two-tailed). **h.** Median commutative loss after training in control and ablation were 2.55e-4 and 0.09; the distributions in the two groups also differed significantly (Mann–Whitney U = 8273, n = 100, P < 2 × 10<sup>−15</sup> two-tailed). 

After training, two 32-dimension latent vectors corresponding to the single-transformations were projected to two-dimensional space using principle component analysis for visualization (Fig. 3). In colour qualia space (Fig. 3a), the same colour with different shapes was arranged into clusters. In shape qualia space (Fig. 3b), the same shapes with different colour were arranged into clusters. Furthermore, we observed that the same shape was arranged linearly from the origin in the shape qualia space. Thus, the latent vectors could be divided into two different metric spaces corresponding to colour and shape. 



Figure 3: Learned metric spaces. (a) Metric space corresponding to the colour transformation. (b) Metric space corresponding to the shape transformation. Sixteen different letters in 32 different colours were plotted to learned metric spaces. Each space was mapped in 2D using PCA for visualization. Contribution rate: 100.0% in colour space, 62.2% in shape space. For visualization, the background colour was changed from black to white. 

## **Discussion** 

Here, we showed that the discriminative structure of qualia is a combination of multiple metric spaces that can be constructed autonomously by the algebraic independence learning. First, we established the connection between the algebraic independence between transformations and the generalized invariant transformation equation of a vector transformation parameter. Then, we tested that the brain can autonomously acquire the invariant transformation equation through representation learning to satisfy the algebraic independence between neural network modules and project sensory information onto multiple metric spaces to independently evaluate the differences and similarities in each qualiatype. 

Several theories of consciousness (Tononi 2008; Tononi and Edelman 1998; Edelman 2003; Seth _et al._ 2006; Tononi _et al._ 2016) suggest that a fundamental property of conscious states is that they are both integrated (they cannot be divided into independent components) and differentiated (they can choose from an enormous number of conscious states). These theories assumed independence between elements. Integration and independence are therefore contradictory. However, if we assume independence between transformations, integration can be interpreted as the composition by a commutative product, a necessary condition for defining independence. In addition, the independence between elements is interpreted as transformation parameters, each transformation maintains other independent transformation parameters invariant. The differentiation in the conscious property can also be explained by an enormous variation in the composition of the independent transformation parameters. Since groups of neurons responding to invariant properties of objects are more likely to contribute to conscious experience (Tononi and Edelman 1998), the construction of the invariant transformation equations and qualia categorisation should be related to conscious experience. 

Sperry (Sperry 1987) argued that consciousness cannot be explained by reductionism alone, which assumes that a whole system can only be reduced to its parts and the law of the parts, because of the existence of downward causation (Sperry 1987; van Gulick 2001; Chalmers 2006; Campbell 1974). Downward causation is a causal relationship from higher level relationships to lower-level parts of themselves. Mind (free will) is an example of the downward causation because it must have a causal power over the brain and body without any additional matter other than body. Learning the algebraic 

structure used here is also downward causation, because the algebraic structure is a higher-level information structure that cannot be observed directly from its parts, but the information can be evaluated intrinsically. Importantly, algebra is not top-down information processing that requires additional brain regions for calculation. Algebra is macro-relationship rather than a state of microelements. Each macro-component consists of micro-elements and requires no additional matter other than the micro-elements. To our knowledge, algebraic structure learning is a new mathematical formulation of the downward causation between the macro-micro hierarchy (Simon 1977) and a mechanism of the downward causation is not addressed in current major theories of consciousness (Seth and Bayne 2022). 

Our experiment is limited to the categorisation of two qualia and our formulation assumes that the sensory input has only a single object in a scene. When the number of transformations is greater than two, algebraic independence can be defined between arbitrarily chosen pairs of transformations. Therefore, the variety of transformation pairs satisfying the algebraic independence provides the possibility to define a more complex algebraic structure, including an asymmetry structure or conditional independence (Simpson 2018). With such a complex algebraic structure, extensive research is needed in the future to construct a more realistic qualia structure. In addition, the mathematical principle that determines the conscious access (Baars 2002) from the artificial qualia structure needs to be established. Regarding the single object restriction, the addition operation that is used in the multi-object representation (Christopher _et al._ 2019) satisfies commutativity in the condition of the algebraic independence, suggesting the possibility of integrating the multi-object decomposition into our theory. This issue is also important because it involves the formulation of target selection by attention from the complex multi-object scenes. 

## **Conclusions** 

Our mathematical theory of qualia discrimination and constructive method show that how brain can autonomously construct multiple metric spaces corresponding to qualia types through algebraic structure learning between neural networks without constraining axes to be independent and algebraic structure learning is a new formulation of the downward causation, suggesting that our theory can contribute to the further development of the mathematical theory of consciousness. 

## **_Reference_** 

1. Müller, J., _Elements of Physiology_ . Hard Press (2017). 

2. Freemann, W. J., Simulation of Chaotic EEG Patterns with a Dynamic Model of the Olfactory System. _Biol. Cybern._ **56** , 139–150 (1987) 

3. Jackendoff, R., _Consciousness and the Computational Mind_ . The MIT Press, Cambridge, Massachusetts (1987). 

4. O’Regan, J. K. & Noё, A., A sensorimotor account of vision and visual consciousness. _Behav. and Brain Sci._ **24** , 939–1031 (2001). 

5. Stanley, R.P., Qualia Space. _J. Conscious. Stud._ **6** , 49–60 (1999). 

6. Fekete, T. & Edelman, S., Towards a computational theory of experience. _Conscious. Cogn._ **20** , 807–827 (2011). 

7. Yoshimi, J., Phenomenology and connectionism. _Front. Psychol._ **2** , 10.3389/fpsyg.2011.00288 (2011). 

8. Prentner, R., Consciousness and topologically structured phenomenal spaces. _Conscious. Cogn._ **70** , 25–38 (2019). 

9. Northoff, G., Tsuchiya, N. & Saigo, H., Mathematics and the Brain: A Category Theoretical Approach to Go Beyond the Neural Correlates of Consciousness. _Entropy_ **21** , 10.3390/e21121234 (2019). 

10. Signorelli, C.M., Wang, Q. & Khan, I., A Compositional Model of Consciousness based on Consciousness-Only. _Entropy_ **23** , 10.3390/e23030308 (2021). 

11. Chalmers, D.J., _The Conscious Mind_ . Oxford University Press, (1996). 

12. Seth, A.K. & Bayne, T., Theories of consciousness. _Nat. Rev. Neurosci._ **23** , 439–452 (2022). 

13. Del Pin, S.H, Skóra, Z., Sandberg, K. Overgaard, M. & Wierzchoń, M., Comparing theories of consciousness: why it matters and how to do it. _Neurosci. Consciousness_ **7** , 1–8 (2021). 

14. Browning, H. & Veit, W., The Measurement Problem in Consciousness. _Philos. Top._ **48** , 85–108 (2020). 

15. Pinto, Y & Stein. T., The hard problem makes the easy problems hard – a reply to Doerig et al. . _Cong. Neurosci._ **12** , 97–98 (2021). 

16. Piaget, J., _The Psychology of Intelligence_ . Routledge and Kegan Paul, London (1950). 

17. Husserl, H., _The Idea of Phenomenology_ . The Hague: M. Nijhoff (1958). 

18. Graziano, M.S., A conceptual framework for consciousness. _Proc. Natl. Acad. Sci. USA_ **119** , 10.1073/pnas/2116933119 (2022). 

19. Searle, J.R., Minds, Brains, and Programs. _Behav. Brain Sci._ **3** , 417–457(1980). 

20. Kuniyoshi, Y., Fusing autonomy and sociality via embodied emergence and development of behaviour and cognition from fetal period. _Philos. Trans. R. Soc. B: Biol. Sci_ ., 10.1098/rstb.2018.0031 (2018). 

21. Chrisley, R., Philosophical foundations of artificial consciousness. _Artif. Intell. Med._ **44** , 119–137 (2008). 

22. Clowes, R.W & Seth, A.K., Aximos, properties and criteria: Roles for synthesis in the science of consciousness. _Artif. Intell. Med._ **44** , 91–104 (2008). 

23. Seth, A., Explanatory Correlates of Consciousness: Theoretical and Computational Challenges. _Cogn. Comput._ **1** , 50–63 (2009). 

24. Fumero, M., Cosmo, L., Melzi, S., Rodolà, E., Learning disentangled representation via product manifold projection, _PMLR_ **139** (2021). 

25. Prakash C., Fields, C., Hoffman, D.D., Prentner, R. & Singh, M., Fact, Fiction, and Fitness. _Entropy_ **22** , 10.3390/e22050514 (2020). 

26. Nagel, T., What is it like to be a bat? _The Philosophical Review_ **_83_** , 435–450 (1974). 

27. Kleiner, J., Mathematical Models of Consciousness. _Entropy_ **22** , 10.3390/e22060609 (2020). 

28. Simpson, A., Category-theoretic Structure for Independence and Conditional Independence. _Electron. Notes Theor. Comput. Sci._ **336** , 281–297 (2018). 

29. Sperry, R., Structure and Significance of the Consciousness Revolution. _J. Mind Behav._ **8** , 37–66 (1987). 

30. Van Gulick, R., Reduction, Emergence and Other Recent Options on the Mind/Body Problem. _J Conscious Stud._ **8** , 1–34 (2001). 

31. Chalmers, D. Strong and Weak Emergences, _The Re Emergence of Emergence: The Emergenist Hypothesis from Science to Religion_ , eds. Clayton P. and Davies P., Oxford: Oxford University Press, 244-254 (2006). 

32. Campbell, D.T., ‘Downward Causation’ in Hierarchically Organised Biological Systems. _In Studies in the philosophy of biology; Reduction and related problems_ , eds. Ayala., F. and Dobzhansky, T., University of California Press, 179–186 (1974). 

33. Simon, H.A, _The Organization of Complex System_ . In: Models of Discovery. Boston Studies in the Philosophy of Science **54** , Springer, 245-261 (1977). 

34. Higgins, I. et al., β -VAE: Learning Basic Visual Concepts with a Constrained Variational Framework. _Proc. of ICLR_ (2017). 

35. Comon, P., Independent Component Analysis, A new concept? _Signal Process._ **36** , 287–314 (1994). 

36. Pitts, W. & McCulloch, W.S., How We Know Universals: The Perception of Auditory and Visual Forms. _Bull. Math. Biophys._ **9** , 127–147 (1947). 

37. Cassirer E., The Concept of Group and the Theory of Perception. _Philos. Phenomenol. Res._ **5** , 1– 36 (1944). 

38. Hoffman, W. C., The Lie Algebra of Visual Perception. _J. Math. Psychol._ **3** , 65–98 (1966). 

39. Otsu, N., Recognition of Shape and Transformation: An Invariant-theoretical foundation. _Sci. on_ 

   - _Form: Proc. of the 1st Int. Symp. for Sci. on Form_ , KTK Scientific Publishers, Tokyo (1986). 

40. Higgins, I., et al., Towards a Definition of Disentangled Representations. _arXiv preprint_ , arXiv:1812.02230 (2018). 

41. Puthawala, M. et al., Globally Injective ReLU Networks. _J. Mach. Learn. Res._ **23** , 1–55 (2022). 

42. Krizhevsky, A., Sutskever, I. & Hinton, G.E., ImageNet Classification with Deep Convolutional Neural Networks. In _Adv. In Neural Inf. Process. Syst._ **25** ,1097-1105 (2012). 

43. Lin, M., Chen, Q. & Yan, S., Network in Network. _arXiv: 1312.4400_ (2014). 

44. Kingma, D.P. & Dhariwal, P., Glow: Generative Flow with invertible 1x1 Convolutions. _In Adv. in Neural Inf. Process Syst._ **31** , 10236-10245(2018). 

45. Lezcano-Casado, M., Trivializations for Gradient-based Optimization on Manifolds. _In Adv. in Neural Inf. Process Syst._ **32** , 9154-9164(2019). 

46. Salimans, T. & Kingma, D.P., Weight Normalization: A Simple Reparametrization to Accelerate Training of Deep Neural Networks. _In Adv. In Neural Inf. Process Syst._ **29** , 901-909 (2016). 

47. Hoffer, E., Banner, R., Golan, I. & Soudry, D., Norm matters: efficient and accurate normalization schemes in deep networks. _In Adv. In Neural Inf. Process Syst._ **31** , 2164-2174 (2018). 

48. Liu, L. et al., On the Variance of the Adaptive Learning Rate and Beyond. _Proc. of ICLR_ (2020). 

49. Paszke, A. et al., PyTorch: An Imperative Style, High-Performance Deep Learning Library. _In Adv. in Neural Inf. Process Syst._ **32** , 8024-8035 (2019). 

50. Tononi, G., Consciousness as Integrated Information: a Provisional Manifesto. _Biol. Bull._ **215** , 216–242 (2008). 

51. Tononi, G. & Edelman, G.M., Consciousness and Complexity. _Science_ **282** , 1846–1851 (1998). 

52. Edelman, G.M., Naturalizing consciousness: A theoretical framework. _Proc. Natl. Acad. Sci. USA_ **100** , 5520–5524 (2003). 

53. Seth, A.K., Izhikevich, E., Reeke, G.N. & Edelman, G.M., Theories and measures of consciousness: An extended framework. _Proc. Natl. Acad. Sci. USA_ **103** , 10799–10804 (2006). 

54. Tononi G., Boly, M., Massimini, M. & Koch, C., Integrated information theory: from consciousness to its physical substrate. _Nat. Rev. Neurosci._ **17** , 450–461, 2016. 

55. Baars, B.J., The conscious access hypothesis: origins and recent evidence. _Trends Cogn. Sci._ **6** , 47–52 (2002). 

56. Christopher, P. et al., MONet: Unsupervised Scene Decomposition and Representation. _arXiv preprint_ , arXiv:1901.11390 (2019). 

## **Acknowledgements** 

This paper is based on results obtained under a Grant-in-Aid for Scientific Research (A) JP22H00528. 

## **Data availability** 

All data needed to evaluate the conclusion in the paper are present in the paper and/or the supplementary materials. Additional data can be requested from the corresponding author. 

## **Code availability** 

Source code are available from the corresponding author on reasonable request. 

## **Author Contributions** 

YO substantially contributed to the study conceptualization and the mathematical theory. WS and YO contributed to the experimental design. WS developed a part of software, neural networks design and dataset. YO mainly developed the software, neural networks design and loss function. YO wrote original draft preparation. YK supervised the project. All authors discussed the results and commented on the manuscript. 

## **Competing Interests Statement** 

The authors declare no conflicts of interest associated with the manuscript. 


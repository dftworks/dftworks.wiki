# Plane Wave Basis Functions

## Plane Wave Basis Expansion
$$
|\Psi_{n\vec{k}} \rangle = \sum_{\vec{G}} C_{n\vec{k}} (\vec{G}) |\vec{k} + \vec{G} \rangle
$$

## Plane Wave Function
$$
|\vec{k} + \vec{G} \rangle = \frac{1}{\sqrt{\Omega}} e^{i (\vec{k} + \vec{G}) \cdot \vec{r}}
$$

## Normalization Condition
$$
\langle \vec{k} + \vec{G} | \vec{k} + \vec{G} \rangle_{\Omega} = \frac{1}{\Omega} \int_{\Omega} e^{-i (\vec{k} + \vec{G}) \cdot \vec{r}} e^{i (\vec{k} + \vec{G}) \cdot \vec{r}} d\vec{r} = 1
$$

## Expansion using Fourier Transform
$$
u_{n\vec{k}} (\vec{r}) = \frac{1}{\sqrt{\Omega}} \sum_{\vec{G}} C_{n\vec{k}} (\vec{G})  e^{i \vec{G} \cdot \vec{r}} \quad \text{(FFT backward)}
$$

## Fourier Coefficients Calculation

$$
C_{n\vec{k}} (\vec{G}) = \frac{1}{\sqrt{\Omega}} \int_{\Omega} u_{n\vec{k}} (\vec{r}) e^{-i \vec{G} \cdot \vec{r}} d\vec{r}
$$

$$
=\frac{1}{\sqrt{\Omega}} \sum_{j} \frac{\Omega}{N_{\text{FFT}}} u_{n\vec{k}} (\vec{r}_j) e^{-i \vec{G} \cdot \vec{r}_j} 
$$

$$
= \frac{\sqrt{\Omega}}{N_{\text{FFT}}} \sum_{j} u_{n\vec{k}} (\vec{r}_j) e^{-i \vec{G} \cdot \vec{r}_j} \quad \text{(FFT forward)}
$$

## Normalization Condition
$$
\int_{\Omega} |u_{n\vec{k}} (\vec{r})|^2 d\vec{r} = \sum_{\vec{G}} |C_{n\vec{k}} (\vec{G})|^2 = 1
$$

The normalization condition is that the probability of finding the electron in the unit cell is one.
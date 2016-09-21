This tutorial describes how new abstraction models can be defined so that the *Construe* algorithm can be used for the interpretation of different time series, beyond the electrocardiogram (ECG). As an example, the [T wave abstraction pattern](https://github.com/citiususc/construe/blob/public/construe/knowledge/abstraction_patterns/segmentation/twave.py) is used.

#Prerequisites

You know the terminology and formalism supporting the framework. It might be painful, but you really should read the main paper [1] to understand the intuition and ideas behind each concept.

#Describing representation entities: Observables

According to the definition [1], an abstraction model of a domain consists of a set of *Abstraction Grammars* defining an abstraction relation between a set of *Observables*. The first step is then to define a set of *Observables* for our domain.

The framework provides two base classes to define *Observables*: `construe.model.observable.Observable` and `construe.model.observable.EventObservable`. The first one represents observables whose observations have a certain duration, and `EventObservable` represents instantaneous observables. They define three attributes, all of them of the `Variable` type. A `Variable` may take a value that is an `Interval`, so we can represent uncertainty in the value of a given attribute. All three attributes are related to the temporal location of the observable:
 - `start`: Represents the beginning of the observable. 
 - `time`: Represents the reference time for the observable. It is usually equal to the `start` attribute.
 - `end`: Represents the end of the observable.

For `EventObservable` instances, all three attributes take always the same value.

The first step is then to define the set of observables for our problem, by subclassing the appropriate *Observable* base class. For example, to conjecture a *T wave* we require the observation of a leading environment *QRS complex* and a signal *Deflection* that is abstracted in the *T wave* hypothesis. These entities are defined as follows:

```python
from construe.model import Observable

class TWave(Observable):
    """
    Observable that represents a T Wave

    Attributes
    ----------
    amplitude:
        Dictionary with the amplitude in mV of the T wave in each lead, indexed
        by lead.
    """
    def __init__(self):
        super(TWave, self).__init__()
        #The single reference will correspond to the start time
        self.time = self.start
        self.amplitude = {}


class QRS(Observable):
    """
    Observable that represents a QRS complex

    Attributes
    ----------
    shape:
        Dictionary with the shape of the QRS complex in each lead, indexed
        by lead.
    """
    def __init__(self):
        super(QRS, self).__init__()
        self.shape = {}


class Deflection(Observable):
    """
    This class represents a signal deviation consistent with the electrical
    activity of the cardiac muscle fibers. It is associated with a certain
    energy level derived from the wavelet decomposition/reconstruction of the
    signal.
    """
    def __init__(self):
        """Creates a new Deflection instance, at level 0"""
        super(Deflection, self).__init__()
        #The single reference will correspond to the start variable
        self.time = self.start
        self.level = {}
```

As you can see, an *Observable* may define new attributes to represent specific information. 

# Describing knowledge: Abstraction Patterns

The most important element in an abstraction model is the set of abstraction grammars generating the abstraction patterns that will support the hypothesize-and-test cycle implemented by the *Construe* algorithm. As defined in [1], an abstraction grammar is a [right-linear formal attributed grammar](https://en.wikipedia.org/wiki/Regular_grammar), describing a sort of regular expression in the observables alphabet and allowing the description of temporal and value constraints between them.

To make it simpler the definition of grammars, they are described as the equivalent [finite automaton](https://en.wikipedia.org/wiki/Nondeterministic_finite_automaton), where non-terminals are replaced by states, and rules are described as transitions between states. For example, the grammar to describe the *T wave* abstraction pattern has the following form:


>  H = q<sub>Tw</sub> → q<sub>QRS</sub> [c<sub>1</sub>] D <br/>
>  D → q<sub>Deflection</sub> [c<sub>2</sub>]

where `c<sub>1</sub>` describes the constraints involving the *QRS* observation, and `c<sub>2</sub>` describes the constraints involving the *Deflection* observation.

#References

[1]: T. Teijeiro and P. Félix: *On the adoption of abductive reasoning for time series interpretation*, 2016,  [arXiv:1609.05632](http://arxiv.org/abs/1609.05632).
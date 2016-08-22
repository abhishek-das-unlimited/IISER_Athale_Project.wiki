Welcome to the IISER_Athale_Project wiki!

The shape and size of cellular systems is of fundamental importance to their func-
tionm and has been explained by equilibrium mechanics of soap bubbles [1]. However we
know that most biomolecular structures in particular the intra-cellular cytoskeleton do
not behave like simple solids, showing aspects of viscoelasticity [2]. Additionally mem-
brane mechanics plays a crucial role in cell shape determination as seen in the theoretical
and experimental study by the Mukhopadhyay lab [3]. Cellular automata are a popular
method of simulating the process of single-cell and multi-cellular growth dynamics with
an integration with the reaction-kinetics at a single cell level [4]. More recently develop-
mental biologists have applied vertex models (from foam theory) to the problem of cell
shape [5]. The question that however remains unanswered is one of the integration of
the known feedback loops in the signalling cascades. An approach recently developed by
Leah Edelstein-Keshet's lab has shown a way to integrate cell-mechanics and signalling
components [6].
In this project you will use some of the insights from detailed models of microtubule-
motor and acto-myosin mechanics,[7, 8, 9] to improve on an existing model of cell shape
dynamics. This model is a cellular automata implementation of a Potts Model. Currently
the model only denes an energy term for the membrane and results in some trivial
solutions. Your goals in the project will involve understanding the existing simulation
written in MATLAB, running it to demonstrate the expected optimization of arbitrary
cell shapes in a 2D system with a perimeter and area-energy term [10]. The next step
will be to arrive at a mechanical function to represent the energy of contractile forces as
well as extra-cellular forces that will likely modify cell shape. And nally an integration
with a minimal Rho-GTPase signalling model [11] will allow the evaluation of the shapes
obtained to mimic the neurite outgrowth in stem-cell and PC12 cell dierentiation. The
comparison of cell shapes with experiments will be initially purely qualitative. In future,
a quantitative measure of cell shape to compare between the simulation and experiment
will be required.
This work will improve our understanding of the mechano-chemical baiss of cell shape
and provide testable predictions for experimental validation.
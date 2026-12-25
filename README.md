# Active Matter

How do locally driven particles and chemical reactions generate motion, stresses and changing shapes? Covers active materials and physical models of them, including robotic swarms. Software organisms belong in Digital Life; robot control belongs in Embodiment.

## Physical foundations and collective motion

- **Vicsek model** - Constant-speed particles align locally under noise. Later work finds a discontinuous transition through dense traveling bands in a disordered gas. Fluctuations select this microphase separation, unlike bulk separation in the active Ising model. [Vicsek et al. 1995](<https://arxiv.org/abs/cond-mat/0611743> "Novel Type of Phase Transition in a System of Self-Driven Particles; Phys. Rev. Lett."), [Grégoire and Chaté 2004](<https://arxiv.org/abs/cond-mat/0401208v1> "Onset of Collective and Cohesive Motion; Phys. Rev. Lett."), [Solon et al. 2015](<https://arxiv.org/abs/1406.6088v3> "From Phase to Microphase Separation in Flocking Models: The Essential Role of Nonequilibrium Fluctuations; Phys. Rev. Lett.").
    - **Vicsek phase coexistence** - Continuous-time simulations find several phase-separation regimes and split the coexistence region in two. Ordered liquid coexists steadily or intermittently with bands. Part of the ordered-liquid region is metastable. [Duan et al. 2026](<https://arxiv.org/abs/2610.26569v1> "Phase Diagram of the Two-Dimensional Vicsek Model; arXiv"), [Duan et al. 2026](<https://arxiv.org/abs/2610.26561v1> "Coexistence phase of the two-dimensional Vicsek model; arXiv").
- **Motility-induced phase separation** - Strong density-dependent slowing traps self-propelled particles in crowded regions, reinforcing further accumulation. Theory and simulations show separation into dense and dilute phases without attractive forces. [Tailleur and Cates 2008](<https://doi.org/10.1103/PhysRevLett.100.218103> "Statistical Mechanics of Interacting Run-and-Tumble Bacteria; Phys. Rev. Lett."), [Cates and Tailleur 2015](<https://doi.org/10.1146/annurev-conmatphys-031214-014710> "Motility-Induced Phase Separation; Annu. Rev. Condens. Matter Phys.").
- **Active-matter hydrodynamics** - Reviews theories connecting local energy consumption to collective motion, stresses and instabilities. Distinguishes polar and nematic order and systems with or without momentum-conserving fluid coupling. [Marchetti et al. 2013](<https://courses.physics.ucsd.edu/2019/Spring/physics235/Marchetti%20et%20al.%20Hydro%20of%20Soft%20Matter.pdf> "Hydrodynamics of soft active matter; Rev. Mod. Phys.").
- **Colloidal flocks** - Electrically driven microscopic rollers develop collective directed motion in confined racetracks. Experiments and interaction modeling connect hydrodynamic coupling to flocks at low density and a polar liquid at higher density. [Bricard et al. 2013](<https://arxiv.org/abs/1311.2017> "Emergence of macroscopic directed motion in populations of motile colloids; Nature").
- **Active nematic tissue defects** - In cultured epithelial sheets, compression built up at the heads of +1/2 defects in cell alignment before cells were extruded. Stress near -1/2 defects was more tensile. Patterned boundaries shifted both defects and extrusion hotspots. [Saw et al. 2017](<https://pmc.ncbi.nlm.nih.gov/articles/PMC5439518/> "Topological defects in epithelia govern cell death and extrusion; Nature").
- **Polar streams** - Janus dimers move faster in dense streams than in surrounding flocks. Density-strengthened nematic alignment drives an inward flux in the model, condensing an already ordered flock without the slowing that drives standard MIPS. [Hahn et al. 2026](<https://arxiv.org/abs/2611.33007v1> "Polar Streams through Active Condensation in Flocks; arXiv").
- **Motor-driven partitions** - In a confined experiment, motors moving in opposite directions along microtubules maintained separate domains. Adding the motors in sequence produced patterns absent across the tested ratios when both were present from the start. [Suresh et al. 2026](<https://doi.org/10.64898/2026.11.26.769438> "Space partitioning by microtubules and molecular motors; bioRxiv").

## Chemical motion and division

- **Self-propelled oil droplets** - Hydrolysis of supplied precursor creates surfactant gradients and flow that sustain droplet movement. Experiments also show directional motion in chemical gradients, coupling chemical fuel to locomotion. [Hanczyc et al. 2007](<https://doi.org/10.1021/ja0706955> "Fatty Acid Chemistry at the Oil−Water Interface: Self-Propelled Oil Droplets; JACS"); [video](<https://pubs.acs.org/doi/10.1021/ja0706955#supplementary-material>).
- **Active droplets** - Theory and simulations show that externally fueled chemical reactions can sustain droplets and destabilize their shape into division. Provides a compartment-growth mechanism without a lipid membrane. [Zwicker et al. 2017](<https://www.pks.mpg.de/fileadmin/user_upload/MPIPKS/group_pages/BiologicalPhysics/juelicher/Highlights_2017/GaDoADPaMfP2017.pdf> "Growth and division of active droplets provides a model for protocells; Nat. Phys.").

## Active membranes

- **Active membrane deformations** - Motor-driven microtubule bundles inside lipid vesicles generate large, travelling membrane deformations. Experiments and simulations connect bundle forces to shape fluctuations; activity lasts about an hour with supplied ATP. [Sciortino et al. 2025](<https://pmc.ncbi.nlm.nih.gov/articles/PMC12084157/> "Active membrane deformations of a minimal synthetic cell; Nature Physics").
- **Membrane tension gradients** - After local actin cortex activation in dividing HeLa cells, a fluorescent probe indicated higher membrane tension on the opposite side. Tether forces also reflect membrane attachment to the cortex, which appeared stronger on the activated side. [Panda and Fischer-Friedrich 2026](<https://journals.aps.org/prxlife/abstract/10.1103/pgh8-36l1> "Localized Actin Cortex Perturbation Generates Cell-Scale Membrane Tension Gradients; PRX Life").

## Open questions

- Which mechanisms transfer between idealized particle models and driven physical or biological systems?
- When a force changes across a cell, how much comes from the membrane and how much from its attachment to the cortex?
- When do recurring structures acquire heritable variation, rather than only persist, move or split?

## Related topics

- [Hyperorganism](https://hyperorganism.github.io/)
- [Primordial particle systems](https://hyperorganism.github.io/digital-life/#reproduction-and-artificial-chemistry) - Designed motion rules generate recurring structures in a computational world.
- [Collective behavior](https://hyperorganism.github.io/collective-life/#coordination-and-construction) - Coordination and evolutionary individuality ask additional questions beyond physical ordering.
- [Pattern formation](https://hyperorganism.github.io/morphogenesis/#chemical-pattern-formation) - Chemical waves and spatial instability connect dynamics to form.
- [Compartments and heredity](https://hyperorganism.github.io/synthetic-life/#compartments-and-heredity) - Division alone does not supply replication of inherited information.
- [Epithelial connectivity and repair](https://hyperorganism.github.io/morphogenesis/#growth-and-repair) - Removing damaged cells reconnects a tissue and changes subsequent elimination.

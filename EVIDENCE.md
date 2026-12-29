# What was found: Shared encoder many heads

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
The wider pain is real for large robot models. Dreamscale says cloud serving only makes economic sense if each GPU serves many robots, and that fleets run many fine-tuned versions (https://www.dreamscalelabs.com/blog/serving-256-robots/). Its launch post says robotics companies had GPUs with long idle periods between bursts (https://www.ycombinator.com/launches/U24-dreamscale-labs-running-robot-brains-in-the-cloud). These are a seller's claims. For JEPA models specifically: none found.

## Who might pay
Robot makers or installers with many separately tuned models, or a robot-model cloud such as Dreamscale or Reactor adding it as a feature. No named JEPA buyer was found.

## What the second check changed
The status stays the same, but the main company claim was too strong. Dreamscale's test of 24 fine-tuned versions in shared batches is an engineering result on pi0.5, and its post says a node shared by several customers 'would likely need' this. Its live docs say the cheaper LoRA training mode merges the add-on into full weights before export, and that a server starts for a deployment when a robot connects. So its docs do not show customers sharing one base model today. Reactor is a second next-door seller the first answer left out of this idea: its customer Markov Robotics trains dozens of checkpoints a day and runs each one it tests as its own deployment. The pain Markov describes is stopping the robot to swap models, not paying for idle GPUs. The case for one shared predictor is also firmer now. The RoboJEPA paper confirms a frozen V-JEPA 2.1 encoder, one predictor for 12 robot types, and only a small input layer plus a learned offset per robot. Promise stays at 2, not 1, because JEPAGeneralist reports that predictors trained on narrow robot data generalize poorly, so some tuning per site may still be needed.

## Closest matches
- [Dreamscale Labs training docs](https://docs.dreamscalelabs.com/training.md) (company, near): Fine-tunes robot models, including Cosmos 3 Nano Policy and LingBot-VA, on a customer's data; its fast mode trains a small add-on and then merges it into standard full weights before deployment.
- [Reactor Serve, Markov Robotics customer story](https://www.reactor.inc/blog/markov-robotics) (company, near): Describes a robotics company running each tested checkpoint as its own hosted deployment and switching a live robot between them with no missed control steps; one instance of its model also drives two robots with different hands.
- [RoboJEPA full text (arXiv 2610.10515)](https://arxiv.org/html/2610.10515) (paper, near): Trains one JEPA predictor on top of a frozen V-JEPA 2.1 encoder for 12 robot types, keeping only a separate input layer and learned offset per robot, with predictors from 0.02 to 8.4 billion parameters.
- [JEPAGeneralist (arXiv 2612.19163)](https://arxiv.org/abs/2612.19163) (paper, loose): Says JEPA predictors trained on narrow robot data struggle outside that data, and improves a predictor by teaching it motion from large video world models while the JEPA encoder stays frozen.
- [ViewDreamer (arXiv 2611.26981)](https://arxiv.org/abs/2611.26981) (paper, loose): Builds one robot world model that accepts different numbers and placements of cameras, which weakens the case for one model per camera setup.
- [Dreamscale Labs, 'Serving 256 robots from a single node'](https://www.dreamscalelabs.com/blog/serving-256-robots/) (company, near): Measures one 8-GPU machine serving the pi0.5 robot model to 256 robots, or about 157 robots when 24 fine-tuned versions share the same base and the same batches; sharing one vision encoder across the versions saved only 3 to 4 ms, and its effect on quality was not measured.
- [Dreamscale Labs product and docs](https://docs.dreamscalelabs.com/deployments.md) (company, near): Lets a customer upload its own fine-tuned robot model, including models that predict future video and actions such as Cosmos 3 Nano Policy and FLUX 3 Action, and by default runs a server only while the robot is connected; its home page lists $5 per robot-hour.
- [MotionServe (arXiv 2611.30083)](https://arxiv.org/abs/2611.30083) (paper, near): Serves many task-specific robot models from one frozen shared base with a small add-on per model, tested with up to 96 simulated robots on one H200 GPU; it covers vision-language-action models, not world models.
- [JoyNexus (arXiv 2607.16074)](https://arxiv.org/abs/2607.16074) (paper, near): A shared service where many customers fine-tune, run and test robot models at once on resident shared base models, each with its own isolated slot.
- [Visual Perception Engine (arXiv 2508.11584)](https://arxiv.org/abs/2508.11584) (open source, near): Runs one shared DINOv2 vision model on a robot's GPU and feeds several small task models (depth, object detection, segmentation) in parallel, up to 3 times faster than running them one after another; the small models do perception, not prediction.
- [RoboJEPA (arXiv 2610.10515)](https://arxiv.org/abs/2610.10515) (paper, loose): Trains one JEPA world model across 12 robot types, with only a small input layer and offset kept separate per robot, and scales the predictor to 8 billion parameters; this is the simple alternative to one predictor per robot.

## Turned out not to match
- Dreamscale Labs, as described in the one-sentence answer: the 24 shared fine-tuned versions were a benchmark on pi0.5, not a documented live service for many customers, and pi0.5 is not a world model or JEPA.
- Visual Perception Engine: it really does share one encoder across several task models, but those do depth, detection and segmentation on one robot, not prediction per robot or per site.

## LLM companies it came from
Nodus Compute, SambaNova, Featherless

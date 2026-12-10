# DELTA: Dense Long-Term Action Anticipation from Procedural Transcripts

**Elena Bueno-Benito, Mariella Dimiccoli**
Institut de Robòtica i Informàtica Industrial (IRI), CSIC-UPC, Barcelona

*AAAI Conference on Artificial Intelligence (AAAI), 2027*

## Abstract

Dense long-term action anticipation (DLTA) aims to predict future action sequences and their durations over long horizons. Existing approaches rely on costly frame-level temporal annotations for supervision. We investigate whether DLTA can instead be learned from video transcripts alone — ordered action sequences without temporal boundaries or duration labels. To this goal we introduce DELTA, the first framework for DLTA trained using only video transcripts. DELTA unifies temporal alignment, segmentation, and anticipation within a single encoder-decoder architecture, exploiting transcript supervision through three complementary objectives: weak temporal alignment, sequence-level consistency, and semantic grounding. 
Together, these objectives enable robust learning despite the absence of frame-level supervision. Experiments on three benchmark datasets establish the first weakly supervised baseline for DLTA. Despite relying on substantially weaker annotations, DELTA clearly outperforms the only prior weakly supervised method and narrows the gap to fully supervised methods, reaching comparable accuracy on Breakfast. 
Our analysis further shows that transcript-level supervision statistics reduce frequency bias and, combined with training-time video context, improve the anticipation of rare actions

## Code

🚧 Code will be released soon.

## Citation

```bibtex
@inproceedings{BuenoBenito2027delta,
  author    = {Elena Bueno-Benito, Nicola Galliera and Mariella Dimiccoli},
  title     = {{DELTA}: Dense Long-Term Action Anticipation from Procedural Transcripts},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```

## Acknowledgments

This work was supported by grant PRE2020-094714 and project PID2023-151351NB-I00, funded by MCIN/AEI/10.13039/501100011033, by the European Social Fund (ESF) and by ERDF, UE.

## License

This project is released under the [MIT License](LICENSE).

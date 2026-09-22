# Data for the CMSSW [RecoTICL/Superclustering](https://github.com/cms-sw/cmssw/tree/master/RecoTICL/Superclustering) package

The ONNX models that the TICL superclustering plugins read.

The files are copies of the models in [cms-data/RecoHGCal-TICL](https://github.com/cms-data/RecoHGCal-TICL)
V00-10-00. The TICL code moved from `RecoHGCal/TICL` to the `RecoTICL` subsystem. The model content does
not change. `RecoHGCal-TICL` keeps its files for the older release cycles.

## Models

| File | Read by | Input | Output |
|---|---|---|---|
| `supercls_v3.onnx` | `TracksterLinkingbySuperClusteringDNN` | `batch x 18` features of a trackster pair, `SuperclusteringDNNInputV3` | the score that the second trackster is a bremsstrahlung photon of the first. The working point is 0.57247 |
| `regression_v1.onnx` | `EGammaSuperclusterProducer` | `batch x 8` features | `batch x 1`, the regressed supercluster energy |

The input features are defined in `SuperclusteringDNNInputs.h` of `RecoTICL/Superclustering`.

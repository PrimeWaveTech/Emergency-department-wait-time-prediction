Emergency department wait-time prediction¶
Existing baseline | Brownfield starting notebook
Client issue: The existing model reports acceptable development results, but operational reviews show systematic underestimation of prolonged waiting times.

Scope: Synthetic operational research; estimate the wait to first assessment at patient arrival. Not for clinical decisions.

Starting state: A working complete-case regression and historical diagnostic evaluation are provided. The investigation and new modeling workflow below are unfinished. All four inputs are pre-generated before recording. Keep these files together in one directory.

Preparation disclosure: Revised scaffold prepared before recording. Routine baseline refitting, common classifier configuration, metric calculations, prediction-grid construction, and output formatting are supplied. Seven LIVE sections remain incomplete: diagnostic aggregation, patient-period construction and event labeling, controlled training, survival reconstruction, acceptance logic, validation-only selection, and independent evaluation. No newly trained models or experimental outputs are provided. Complete the marked placeholders during recording, explain the supporting code, and document the measured findings. Preserve the original inputs.

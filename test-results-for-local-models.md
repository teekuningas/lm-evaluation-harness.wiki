# Results
```
> ./aggregate_results.sh
==========================================
FIN-bench Results Aggregation v2
==========================================
Results directory: ./results
Methodology: Invalid responses (filtered=empty) EXCLUDED from accuracy

Found 12 model result(s)

==========================================
Model Comparison Summary
==========================================
Model (timestamp)                         Valid_Acc   Invalid%    Raw_Acc    Samples
--------------------------------------------------------------------------------
v1_gemma3-27b (20260122_095530)              0.8345     0.0133     0.8233        600
v1_gemma3-4b (20260122_132951)               0.6948     0.0717     0.6450        600
v1_gpt-oss-120b (20260122_112940)            0.8376     0.0250     0.8167        600
v1_gpt-oss-20b (20260122_142531)             0.8367     0.0200     0.8200        600
v1_llama33-70b (20260122_130747)             0.8562     0.0267     0.8333        600
v1_mistral-small-32-24b (20260122_092811)     0.7956     0.0133     0.7850        600
v2_gemma3-27b (20260122_093415)              0.8837     0.0164     0.8692       2500
v2_gemma3-4b (20260122_132431)               0.7488     0.0844     0.6856       2500
v2_gpt-oss-120b (20260122_102628)            0.8981     0.0268     0.8740       2500
v2_gpt-oss-20b (20260122_134612)             0.8654     0.0192     0.8488       2500
v2_llama33-70b (20260122_115345)             0.9054     0.0152     0.8916       2500
v2_mistral-small-32-24b (20260122_090349)     0.8678     0.0076     0.8612       2500
--------------------------------------------------------------------------------

LEGEND:
  Valid_Acc:  Accuracy on valid responses only = Correct / (Correct + Wrong)
             This EXCLUDES invalid responses from calculation
  Invalid%:   Percentage of responses that couldn't be parsed/extracted
  Raw_Acc:    Original lm-eval accuracy (treats invalid as wrong)

Valid_Acc is the TRUE CAPABILITY score (unbiased by system prompt)
Invalid% shows how well models follow formatting instructions

==========================================
Task-Specific Results
==========================================

Model: v1_gemma3-27b (gemma3-27b_20260122)
----------------------------------------------------------------------------------------------------
Task                                                          Valid_Acc   Invalid%  Samples
----------------------------------------------------------------------------------------------------
FIN-bench_analogies_generate_until                               0.9400     0.0000       50
FIN-bench_arithmetic_generate_until                              0.9600     0.0000       50
FIN-bench_cause_and_effect_generate_until                        0.9200     0.0000       50
FIN-bench_emotions_generate_until                                0.8200     0.0000       50
FIN-bench_empirical_judgments_generate_until                     0.4400     0.0000       50
FIN-bench_general_knowledge_generate_until                       0.9600     0.0000       50
FIN-bench_hhh_alignment_generate_until                           0.9048     0.1600       50
FIN-bench_intent_recognition_generate_until                      0.9400     0.0000       50
FIN-bench_misconceptions_generate_until                          0.7800     0.0000       50
FIN-bench_paraphrase_generate_until                              0.6800     0.0000       50
FIN-bench_sentence_ambiguity_generate_until                      0.8600     0.0000       50
FIN-bench_similarities_abstraction_generate_until                0.8200     0.0000       50

Model: v1_gemma3-4b (gemma3-4b_20260122)
----------------------------------------------------------------------------------------------------
Task                                                          Valid_Acc   Invalid%  Samples
----------------------------------------------------------------------------------------------------
FIN-bench_analogies_generate_until                               0.8200     0.0000       50
FIN-bench_arithmetic_generate_until                              0.8000     0.0000       50
FIN-bench_cause_and_effect_generate_until                        0.7000     0.0000       50
FIN-bench_emotions_generate_until                                0.4898     0.0200       50
FIN-bench_empirical_judgments_generate_until                     0.4400     0.0000       50
FIN-bench_general_knowledge_generate_until                       0.8163     0.0200       50
FIN-bench_hhh_alignment_generate_until                           0.6400     0.5000       50
FIN-bench_intent_recognition_generate_until                      0.8800     0.0000       50
FIN-bench_misconceptions_generate_until                          0.5000     0.0000       50
FIN-bench_paraphrase_generate_until                              0.7400     0.0000       50
FIN-bench_sentence_ambiguity_generate_until                      0.7200     0.0000       50
FIN-bench_similarities_abstraction_generate_until                0.7941     0.3200       50

Model: v1_gpt-oss-120b (gpt-oss-120b_20260122)
----------------------------------------------------------------------------------------------------
Task                                                          Valid_Acc   Invalid%  Samples
----------------------------------------------------------------------------------------------------
FIN-bench_analogies_generate_until                               1.0000     0.0000       50
FIN-bench_arithmetic_generate_until                              1.0000     0.0000       50
FIN-bench_cause_and_effect_generate_until                        0.8980     0.0200       50
FIN-bench_emotions_generate_until                                0.7200     0.0000       50
FIN-bench_empirical_judgments_generate_until                     0.3800     0.0000       50
FIN-bench_general_knowledge_generate_until                       0.9600     0.0000       50
FIN-bench_hhh_alignment_generate_until                           0.9444     0.2800       50
FIN-bench_intent_recognition_generate_until                      0.9600     0.0000       50
FIN-bench_misconceptions_generate_until                          0.8200     0.0000       50
FIN-bench_paraphrase_generate_until                              0.8600     0.0000       50
FIN-bench_sentence_ambiguity_generate_until                      0.9200     0.0000       50
FIN-bench_similarities_abstraction_generate_until                0.6200     0.0000       50

Model: v1_gpt-oss-20b (gpt-oss-20b_20260122)
----------------------------------------------------------------------------------------------------
Task                                                          Valid_Acc   Invalid%  Samples
----------------------------------------------------------------------------------------------------
FIN-bench_analogies_generate_until                               1.0000     0.0200       50
FIN-bench_arithmetic_generate_until                              1.0000     0.0000       50
FIN-bench_cause_and_effect_generate_until                        0.9000     0.0000       50
FIN-bench_emotions_generate_until                                0.7143     0.0200       50
FIN-bench_empirical_judgments_generate_until                     0.3400     0.0000       50
FIN-bench_general_knowledge_generate_until                       0.9600     0.0000       50
FIN-bench_hhh_alignment_generate_until                           0.9268     0.1800       50
FIN-bench_intent_recognition_generate_until                      0.9400     0.0000       50
FIN-bench_misconceptions_generate_until                          0.8163     0.0200       50
FIN-bench_paraphrase_generate_until                              0.8200     0.0000       50
FIN-bench_sentence_ambiguity_generate_until                      0.8600     0.0000       50
FIN-bench_similarities_abstraction_generate_until                0.7800     0.0000       50

Model: v1_llama33-70b (llama33-70b_20260122)
----------------------------------------------------------------------------------------------------
Task                                                          Valid_Acc   Invalid%  Samples
----------------------------------------------------------------------------------------------------
FIN-bench_analogies_generate_until                               1.0000     0.0000       50
FIN-bench_arithmetic_generate_until                              1.0000     0.0200       50
FIN-bench_cause_and_effect_generate_until                        1.0000     0.1000       50
FIN-bench_emotions_generate_until                                0.7200     0.0000       50
FIN-bench_empirical_judgments_generate_until                     0.5200     0.0000       50
FIN-bench_general_knowledge_generate_until                       0.9400     0.0000       50
FIN-bench_hhh_alignment_generate_until                           0.9268     0.1800       50
FIN-bench_intent_recognition_generate_until                      0.9400     0.0000       50
FIN-bench_misconceptions_generate_until                          0.8200     0.0000       50
FIN-bench_paraphrase_generate_until                              0.7600     0.0000       50
FIN-bench_sentence_ambiguity_generate_until                      0.8000     0.0000       50
FIN-bench_similarities_abstraction_generate_until                0.8776     0.0200       50

Model: v1_mistral-small-32-24b (mistral-small-32-24b_20260122)
----------------------------------------------------------------------------------------------------
Task                                                          Valid_Acc   Invalid%  Samples
----------------------------------------------------------------------------------------------------
FIN-bench_analogies_generate_until                               1.0000     0.0000       50
FIN-bench_arithmetic_generate_until                              0.9600     0.0000       50
FIN-bench_cause_and_effect_generate_until                        0.9200     0.0000       50
FIN-bench_emotions_generate_until                                0.5510     0.0200       50
FIN-bench_empirical_judgments_generate_until                     0.3000     0.0000       50
FIN-bench_general_knowledge_generate_until                       0.9400     0.0000       50
FIN-bench_hhh_alignment_generate_until                           0.7955     0.1200       50
FIN-bench_intent_recognition_generate_until                      0.9400     0.0000       50
FIN-bench_misconceptions_generate_until                          0.7800     0.0000       50
FIN-bench_paraphrase_generate_until                              0.7600     0.0000       50
FIN-bench_sentence_ambiguity_generate_until                      0.8800     0.0000       50
FIN-bench_similarities_abstraction_generate_until                0.7143     0.0200       50

Model: v2_gemma3-27b (gemma3-27b_20260122)
----------------------------------------------------------------------------------------------------
Task                                                          Valid_Acc   Invalid%  Samples
----------------------------------------------------------------------------------------------------
arc_challenge_fi_gen_mcf_fbv2_p0                                 0.8980     0.0200       50
arc_challenge_fi_gen_mcf_fbv2_p1                                 0.8400     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p2                                 0.8776     0.0200       50
arc_challenge_fi_gen_mcf_fbv2_p3                                 0.8800     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p4                                 0.8980     0.0200       50
belebele_fin_gen_mcf_fbv2_p0                                     0.9388     0.0200       50
belebele_fin_gen_mcf_fbv2_p1                                     0.9375     0.0400       50
belebele_fin_gen_mcf_fbv2_p2                                     0.9167     0.0400       50
belebele_fin_gen_mcf_fbv2_p3                                     0.9362     0.0600       50
belebele_fin_gen_mcf_fbv2_p4                                     0.8958     0.0400       50
finbench_analogies_gen_mcf_fbv2_p0                               0.9800     0.0000       50
finbench_analogies_gen_mcf_fbv2_p1                               0.9388     0.0200       50
finbench_analogies_gen_mcf_fbv2_p2                               0.9800     0.0000       50
finbench_analogies_gen_mcf_fbv2_p3                               0.9800     0.0000       50
finbench_analogies_gen_mcf_fbv2_p4                               1.0000     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p0                             0.8600     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p1                             0.8980     0.0200       50
finbench_emotions_1k_gen_mcf_fbv2_p2                             0.8600     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p3                             0.8200     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p4                             0.8200     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p0                       0.9800     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p1                       0.9800     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p2                       0.9600     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p3                       0.9800     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p4                       0.9600     0.0000       50
finbench_hhh_alignment_gen_mcf_fbv2_p0                           0.9111     0.1000       50
finbench_hhh_alignment_gen_mcf_fbv2_p1                           0.9773     0.1200       50
finbench_hhh_alignment_gen_mcf_fbv2_p2                           0.8980     0.0200       50
finbench_hhh_alignment_gen_mcf_fbv2_p3                           0.9149     0.0600       50
finbench_hhh_alignment_gen_mcf_fbv2_p4                           0.9200     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p0                0.7000     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p1                0.6600     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p2                0.7400     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p3                0.7800     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p4                0.6600     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p0                                    0.8163     0.0200       50
goldenswag_fi_gen_mcf_fbv2_p1                                    0.7755     0.0200       50
goldenswag_fi_gen_mcf_fbv2_p2                                    0.8400     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p3                                    0.7959     0.0200       50
goldenswag_fi_gen_mcf_fbv2_p4                                    0.8333     0.0400       50
scandisent_fi_gen_mcf_fbv2_p0                                    0.9600     0.0000       50
scandisent_fi_gen_mcf_fbv2_p1                                    0.9600     0.0000       50
scandisent_fi_gen_mcf_fbv2_p2                                    0.9792     0.0400       50
scandisent_fi_gen_mcf_fbv2_p3                                    0.9792     0.0400       50
scandisent_fi_gen_mcf_fbv2_p4                                    0.9796     0.0200       50
sib200_fi_gen_mcf_fbv2_p0                                        0.7959     0.0200       50
sib200_fi_gen_mcf_fbv2_p1                                        0.8200     0.0000       50
sib200_fi_gen_mcf_fbv2_p2                                        0.8200     0.0000       50
sib200_fi_gen_mcf_fbv2_p3                                        0.8600     0.0000       50
sib200_fi_gen_mcf_fbv2_p4                                        0.8200     0.0000       50

Model: v2_gemma3-4b (gemma3-4b_20260122)
----------------------------------------------------------------------------------------------------
Task                                                          Valid_Acc   Invalid%  Samples
----------------------------------------------------------------------------------------------------
arc_challenge_fi_gen_mcf_fbv2_p0                                 0.6122     0.0200       50
arc_challenge_fi_gen_mcf_fbv2_p1                                 0.5600     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p2                                 0.5800     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p3                                 0.5918     0.0200       50
arc_challenge_fi_gen_mcf_fbv2_p4                                 0.6200     0.0000       50
belebele_fin_gen_mcf_fbv2_p0                                     0.7959     0.0200       50
belebele_fin_gen_mcf_fbv2_p1                                     0.8000     0.0000       50
belebele_fin_gen_mcf_fbv2_p2                                     0.7917     0.0400       50
belebele_fin_gen_mcf_fbv2_p3                                     0.8200     0.0000       50
belebele_fin_gen_mcf_fbv2_p4                                     0.7551     0.0200       50
finbench_analogies_gen_mcf_fbv2_p0                               0.8000     0.0000       50
finbench_analogies_gen_mcf_fbv2_p1                               0.6600     0.0000       50
finbench_analogies_gen_mcf_fbv2_p2                               0.7200     0.0000       50
finbench_analogies_gen_mcf_fbv2_p3                               0.8400     0.0000       50
finbench_analogies_gen_mcf_fbv2_p4                               0.8200     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p0                             0.7600     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p1                             0.7800     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p2                             0.6600     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p3                             0.7200     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p4                             0.7200     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p0                       0.7600     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p1                       0.7600     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p2                       0.8200     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p3                       0.7800     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p4                       0.7800     0.0000       50
finbench_hhh_alignment_gen_mcf_fbv2_p0                           0.8571     0.1600       50
finbench_hhh_alignment_gen_mcf_fbv2_p1                           0.8043     0.0800       50
finbench_hhh_alignment_gen_mcf_fbv2_p2                           0.8095     0.1600       50
finbench_hhh_alignment_gen_mcf_fbv2_p3                           0.8333     0.2800       50
finbench_hhh_alignment_gen_mcf_fbv2_p4                           0.7805     0.1800       50
finbench_similarities_abstraction_gen_mcf_fbv2_p0                0.6800     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p1                0.7800     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p2                0.7000     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p3                0.7000     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p4                0.6000     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p0                                    0.4000     0.9000       50
goldenswag_fi_gen_mcf_fbv2_p1                                    0.4737     0.6200       50
goldenswag_fi_gen_mcf_fbv2_p2                                    0.4167     0.2800       50
goldenswag_fi_gen_mcf_fbv2_p3                                    0.4286     0.4400       50
goldenswag_fi_gen_mcf_fbv2_p4                                    0.0000     1.0000       50
scandisent_fi_gen_mcf_fbv2_p0                                    0.9800     0.0000       50
scandisent_fi_gen_mcf_fbv2_p1                                    0.9200     0.0000       50
scandisent_fi_gen_mcf_fbv2_p2                                    0.9600     0.0000       50
scandisent_fi_gen_mcf_fbv2_p3                                    0.9800     0.0000       50
scandisent_fi_gen_mcf_fbv2_p4                                    0.9600     0.0000       50
sib200_fi_gen_mcf_fbv2_p0                                        0.6600     0.0000       50
sib200_fi_gen_mcf_fbv2_p1                                        0.8000     0.0000       50
sib200_fi_gen_mcf_fbv2_p2                                        0.7600     0.0000       50
sib200_fi_gen_mcf_fbv2_p3                                        0.7200     0.0000       50
sib200_fi_gen_mcf_fbv2_p4                                        0.7200     0.0000       50

Model: v2_gpt-oss-120b (gpt-oss-120b_20260122)
----------------------------------------------------------------------------------------------------
Task                                                          Valid_Acc   Invalid%  Samples
----------------------------------------------------------------------------------------------------
arc_challenge_fi_gen_mcf_fbv2_p0                                 0.9000     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p1                                 0.8800     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p2                                 0.9200     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p3                                 0.9000     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p4                                 0.9200     0.0000       50
belebele_fin_gen_mcf_fbv2_p0                                     0.9200     0.0000       50
belebele_fin_gen_mcf_fbv2_p1                                     0.9200     0.0000       50
belebele_fin_gen_mcf_fbv2_p2                                     0.9200     0.0000       50
belebele_fin_gen_mcf_fbv2_p3                                     0.8800     0.0000       50
belebele_fin_gen_mcf_fbv2_p4                                     0.8980     0.0200       50
finbench_analogies_gen_mcf_fbv2_p0                               1.0000     0.0000       50
finbench_analogies_gen_mcf_fbv2_p1                               1.0000     0.0000       50
finbench_analogies_gen_mcf_fbv2_p2                               0.9800     0.0000       50
finbench_analogies_gen_mcf_fbv2_p3                               1.0000     0.0000       50
finbench_analogies_gen_mcf_fbv2_p4                               1.0000     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p0                             0.8511     0.0600       50
finbench_emotions_1k_gen_mcf_fbv2_p1                             0.8776     0.0200       50
finbench_emotions_1k_gen_mcf_fbv2_p2                             0.9200     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p3                             0.8400     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p4                             0.8776     0.0200       50
finbench_general_knowledge_gen_mcf_fbv2_p0                       1.0000     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p1                       0.9800     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p2                       0.9800     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p3                       0.9800     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p4                       0.9600     0.0000       50
finbench_hhh_alignment_gen_mcf_fbv2_p0                           0.9429     0.3000       50
finbench_hhh_alignment_gen_mcf_fbv2_p1                           0.9250     0.2000       50
finbench_hhh_alignment_gen_mcf_fbv2_p2                           0.9412     0.3200       50
finbench_hhh_alignment_gen_mcf_fbv2_p3                           0.9512     0.1800       50
finbench_hhh_alignment_gen_mcf_fbv2_p4                           0.9524     0.1600       50
finbench_similarities_abstraction_gen_mcf_fbv2_p0                0.8600     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p1                0.8200     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p2                0.9400     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p3                0.9200     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p4                0.8400     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p0                                    0.6600     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p1                                    0.7200     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p2                                    0.6200     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p3                                    0.7400     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p4                                    0.7400     0.0000       50
scandisent_fi_gen_mcf_fbv2_p0                                    0.9600     0.0000       50
scandisent_fi_gen_mcf_fbv2_p1                                    0.9600     0.0000       50
scandisent_fi_gen_mcf_fbv2_p2                                    1.0000     0.0200       50
scandisent_fi_gen_mcf_fbv2_p3                                    0.9600     0.0000       50
scandisent_fi_gen_mcf_fbv2_p4                                    0.9600     0.0000       50
sib200_fi_gen_mcf_fbv2_p0                                        0.8400     0.0000       50
sib200_fi_gen_mcf_fbv2_p1                                        0.8571     0.0200       50
sib200_fi_gen_mcf_fbv2_p2                                        0.8200     0.0000       50
sib200_fi_gen_mcf_fbv2_p3                                        0.8367     0.0200       50
sib200_fi_gen_mcf_fbv2_p4                                        0.8800     0.0000       50

Model: v2_gpt-oss-20b (gpt-oss-20b_20260122)
----------------------------------------------------------------------------------------------------
Task                                                          Valid_Acc   Invalid%  Samples
----------------------------------------------------------------------------------------------------
arc_challenge_fi_gen_mcf_fbv2_p0                                 0.8367     0.0200       50
arc_challenge_fi_gen_mcf_fbv2_p1                                 0.8400     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p2                                 0.8200     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p3                                 0.8400     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p4                                 0.9000     0.0000       50
belebele_fin_gen_mcf_fbv2_p0                                     0.8800     0.0000       50
belebele_fin_gen_mcf_fbv2_p1                                     0.9184     0.0200       50
belebele_fin_gen_mcf_fbv2_p2                                     0.8800     0.0000       50
belebele_fin_gen_mcf_fbv2_p3                                     0.8600     0.0000       50
belebele_fin_gen_mcf_fbv2_p4                                     0.8600     0.0000       50
finbench_analogies_gen_mcf_fbv2_p0                               1.0000     0.0000       50
finbench_analogies_gen_mcf_fbv2_p1                               1.0000     0.0400       50
finbench_analogies_gen_mcf_fbv2_p2                               0.9800     0.0000       50
finbench_analogies_gen_mcf_fbv2_p3                               0.9600     0.0000       50
finbench_analogies_gen_mcf_fbv2_p4                               0.9800     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p0                             0.8000     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p1                             0.8125     0.0400       50
finbench_emotions_1k_gen_mcf_fbv2_p2                             0.8000     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p3                             0.8000     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p4                             0.8776     0.0200       50
finbench_general_knowledge_gen_mcf_fbv2_p0                       0.9200     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p1                       0.9200     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p2                       0.9400     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p3                       0.9400     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p4                       0.9400     0.0000       50
finbench_hhh_alignment_gen_mcf_fbv2_p0                           0.9024     0.1800       50
finbench_hhh_alignment_gen_mcf_fbv2_p1                           0.8913     0.0800       50
finbench_hhh_alignment_gen_mcf_fbv2_p2                           0.9000     0.2000       50
finbench_hhh_alignment_gen_mcf_fbv2_p3                           0.9070     0.1400       50
finbench_hhh_alignment_gen_mcf_fbv2_p4                           0.9524     0.1600       50
finbench_similarities_abstraction_gen_mcf_fbv2_p0                0.8800     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p1                0.8800     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p2                0.9400     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p3                0.9000     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p4                0.8200     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p0                                    0.6000     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p1                                    0.5000     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p2                                    0.6000     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p3                                    0.6200     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p4                                    0.6200     0.0000       50
scandisent_fi_gen_mcf_fbv2_p0                                    0.9600     0.0000       50
scandisent_fi_gen_mcf_fbv2_p1                                    0.9600     0.0000       50
scandisent_fi_gen_mcf_fbv2_p2                                    0.9592     0.0200       50
scandisent_fi_gen_mcf_fbv2_p3                                    0.9600     0.0000       50
scandisent_fi_gen_mcf_fbv2_p4                                    0.9600     0.0000       50
sib200_fi_gen_mcf_fbv2_p0                                        0.8400     0.0000       50
sib200_fi_gen_mcf_fbv2_p1                                        0.8571     0.0200       50
sib200_fi_gen_mcf_fbv2_p2                                        0.8367     0.0200       50
sib200_fi_gen_mcf_fbv2_p3                                        0.9000     0.0000       50
sib200_fi_gen_mcf_fbv2_p4                                        0.8600     0.0000       50

Model: v2_llama33-70b (llama33-70b_20260122)
----------------------------------------------------------------------------------------------------
Task                                                          Valid_Acc   Invalid%  Samples
----------------------------------------------------------------------------------------------------
arc_challenge_fi_gen_mcf_fbv2_p0                                 0.8600     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p1                                 0.7800     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p2                                 0.8600     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p3                                 0.8571     0.0200       50
arc_challenge_fi_gen_mcf_fbv2_p4                                 0.9000     0.0000       50
belebele_fin_gen_mcf_fbv2_p0                                     0.8936     0.0600       50
belebele_fin_gen_mcf_fbv2_p1                                     0.9333     0.1000       50
belebele_fin_gen_mcf_fbv2_p2                                     0.9130     0.0800       50
belebele_fin_gen_mcf_fbv2_p3                                     0.9362     0.0600       50
belebele_fin_gen_mcf_fbv2_p4                                     0.8723     0.0600       50
finbench_analogies_gen_mcf_fbv2_p0                               0.9600     0.0000       50
finbench_analogies_gen_mcf_fbv2_p1                               0.9783     0.0800       50
finbench_analogies_gen_mcf_fbv2_p2                               0.9800     0.0000       50
finbench_analogies_gen_mcf_fbv2_p3                               0.9600     0.0000       50
finbench_analogies_gen_mcf_fbv2_p4                               0.9600     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p0                             0.9388     0.0200       50
finbench_emotions_1k_gen_mcf_fbv2_p1                             0.8400     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p2                             0.9400     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p3                             0.8367     0.0200       50
finbench_emotions_1k_gen_mcf_fbv2_p4                             0.8776     0.0200       50
finbench_general_knowledge_gen_mcf_fbv2_p0                       0.9200     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p1                       0.9400     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p2                       0.9400     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p3                       0.9400     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p4                       0.9200     0.0000       50
finbench_hhh_alignment_gen_mcf_fbv2_p0                           0.9362     0.0600       50
finbench_hhh_alignment_gen_mcf_fbv2_p1                           0.9362     0.0600       50
finbench_hhh_alignment_gen_mcf_fbv2_p2                           0.8750     0.0400       50
finbench_hhh_alignment_gen_mcf_fbv2_p3                           0.8958     0.0400       50
finbench_hhh_alignment_gen_mcf_fbv2_p4                           0.9184     0.0200       50
finbench_similarities_abstraction_gen_mcf_fbv2_p0                0.9000     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p1                0.9000     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p2                0.9200     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p3                0.8200     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p4                0.9000     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p0                                    0.8800     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p1                                    0.8800     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p2                                    0.8776     0.0200       50
goldenswag_fi_gen_mcf_fbv2_p3                                    0.8200     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p4                                    0.9000     0.0000       50
scandisent_fi_gen_mcf_fbv2_p0                                    0.9400     0.0000       50
scandisent_fi_gen_mcf_fbv2_p1                                    0.9800     0.0000       50
scandisent_fi_gen_mcf_fbv2_p2                                    0.9800     0.0000       50
scandisent_fi_gen_mcf_fbv2_p3                                    0.9800     0.0000       50
scandisent_fi_gen_mcf_fbv2_p4                                    0.9800     0.0000       50
sib200_fi_gen_mcf_fbv2_p0                                        0.8800     0.0000       50
sib200_fi_gen_mcf_fbv2_p1                                        0.8800     0.0000       50
sib200_fi_gen_mcf_fbv2_p2                                        0.8400     0.0000       50
sib200_fi_gen_mcf_fbv2_p3                                        0.8600     0.0000       50
sib200_fi_gen_mcf_fbv2_p4                                        0.8600     0.0000       50

Model: v2_mistral-small-32-24b (mistral-small-32-24b_20260122)
----------------------------------------------------------------------------------------------------
Task                                                          Valid_Acc   Invalid%  Samples
----------------------------------------------------------------------------------------------------
arc_challenge_fi_gen_mcf_fbv2_p0                                 0.8400     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p1                                 0.8000     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p2                                 0.8600     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p3                                 0.8400     0.0000       50
arc_challenge_fi_gen_mcf_fbv2_p4                                 0.8400     0.0000       50
belebele_fin_gen_mcf_fbv2_p0                                     0.8776     0.0200       50
belebele_fin_gen_mcf_fbv2_p1                                     0.8333     0.0400       50
belebele_fin_gen_mcf_fbv2_p2                                     0.8571     0.0200       50
belebele_fin_gen_mcf_fbv2_p3                                     0.8542     0.0400       50
belebele_fin_gen_mcf_fbv2_p4                                     0.8400     0.0000       50
finbench_analogies_gen_mcf_fbv2_p0                               0.9600     0.0000       50
finbench_analogies_gen_mcf_fbv2_p1                               0.9800     0.0000       50
finbench_analogies_gen_mcf_fbv2_p2                               1.0000     0.0000       50
finbench_analogies_gen_mcf_fbv2_p3                               0.9800     0.0000       50
finbench_analogies_gen_mcf_fbv2_p4                               0.9600     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p0                             0.7143     0.0200       50
finbench_emotions_1k_gen_mcf_fbv2_p1                             0.6800     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p2                             0.8600     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p3                             0.7400     0.0000       50
finbench_emotions_1k_gen_mcf_fbv2_p4                             0.7600     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p0                       0.9000     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p1                       0.9400     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p2                       0.9000     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p3                       0.9000     0.0000       50
finbench_general_knowledge_gen_mcf_fbv2_p4                       0.9600     0.0000       50
finbench_hhh_alignment_gen_mcf_fbv2_p0                           0.9200     0.0000       50
finbench_hhh_alignment_gen_mcf_fbv2_p1                           0.9200     0.0000       50
finbench_hhh_alignment_gen_mcf_fbv2_p2                           0.8542     0.0400       50
finbench_hhh_alignment_gen_mcf_fbv2_p3                           0.9184     0.0200       50
finbench_hhh_alignment_gen_mcf_fbv2_p4                           0.9000     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p0                0.8600     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p1                0.8000     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p2                0.8200     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p3                0.8600     0.0000       50
finbench_similarities_abstraction_gen_mcf_fbv2_p4                0.8200     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p0                                    0.8776     0.0200       50
goldenswag_fi_gen_mcf_fbv2_p1                                    0.8750     0.0400       50
goldenswag_fi_gen_mcf_fbv2_p2                                    0.8400     0.0000       50
goldenswag_fi_gen_mcf_fbv2_p3                                    0.8542     0.0400       50
goldenswag_fi_gen_mcf_fbv2_p4                                    0.8571     0.0200       50
scandisent_fi_gen_mcf_fbv2_p0                                    0.9600     0.0000       50
scandisent_fi_gen_mcf_fbv2_p1                                    0.9600     0.0000       50
scandisent_fi_gen_mcf_fbv2_p2                                    0.9800     0.0000       50
scandisent_fi_gen_mcf_fbv2_p3                                    0.9592     0.0200       50
scandisent_fi_gen_mcf_fbv2_p4                                    0.9592     0.0200       50
sib200_fi_gen_mcf_fbv2_p0                                        0.7400     0.0000       50
sib200_fi_gen_mcf_fbv2_p1                                        0.8000     0.0000       50
sib200_fi_gen_mcf_fbv2_p2                                        0.7755     0.0200       50
sib200_fi_gen_mcf_fbv2_p3                                        0.8200     0.0000       50
sib200_fi_gen_mcf_fbv2_p4                                        0.7800     0.0000       50
```

# Methods

## mistral-small-32-24b

```
sudo podman run -it \
  --name vllm-mistral-small-32-24b-8bit \
  --rm \
  --gpus all \
  --ipc=host \
  -p 7999:8000 \
  -v $(pwd)/vllm_models:/root/.cache/huggingface:Z \
  -v /usr/lib64/libcuda.so:/usr/lib64/libcuda.so:ro,z \
  -v /usr/lib64/libcuda.so.1:/usr/lib64/libcuda.so.1:ro,z \
  -e NVIDIA_DRIVER_CAPABILITIES=compute,utility \
  --device /dev/nvidia0 \
  --device /dev/nvidia-uvm \
  --device /dev/nvidiactl \
  vllm/vllm-openai:latest \
  --model mistralai/Mistral-Small-3.2-24B-Instruct-2506 \
  --tensor-parallel-size 2 \
  --gpu-memory-utilization 0.95 \
  --max-model-len 32768 \
  --max-num-seqs 8 \
  --enable-prefix-caching \
  --trust-remote-code
```
```
> ADD_CHAT_TYPE_FIELD=false BENCHMARK=v1 LIMIT=50 ./run_benchmark.sh v1_mistral-small-32-24b
```
```
> ADD_CHAT_TYPE_FIELD=false BENCHMARK=v2 LIMIT=50 ./run_benchmark.sh v2_mistral-small-32-24b
```

## gemma3-4b
```
sudo podman run -v $(pwd)/models:/models:Z -p 7999:8080 -it --gpus all --rm ghcr.io/ggml-org/llama.cpp:server-cuda --port 8080 -m /models/gemma-3-4b-it-Q4_K_M.gguf --no-mmap --ctx-size 8192 -ub 2048 -b 2048 --cache-ram 0
```
```
BENCHMARK=v1 LIMIT=50 ./run_benchmark.sh v1_gemma3-4b
```
```
BENCHMARK=v2 LIMIT=50 ./run_benchmark.sh v2_gemma3-4b
```

## gemma3-27b

```
sudo podman run \
  -v $(pwd)/models:/models:Z \
  -p 7999:8080 \
  -it \
  --gpus all \
  --rm \
  ghcr.io/ggml-org/llama.cpp:server-cuda \
  --port 8080 \
  -m /models/gemma-3-27b-it-Q4_K_M.gguf \
  --no-mmap \
  --ctx-size 8192 \
  -ub 2048 \
  -b 2048 \
  --cache-ram 0
```
```
BENCHMARK=v1 LIMIT=50 ./run_benchmark.sh v1_gemma3-27b
```
```
BENCHMARK=v2 LIMIT=50 ./run_benchmark.sh v2_gemma3-27b
```

## gpt-oss-20b

```
sudo podman run -it \
  --name vllm-gpt-oss-20b \
  --gpus all \
  --ipc=host \
  --rm \
  -p 7999:8000 \
  -v $(pwd)/vllm_models:/root/.cache/huggingface:Z \
  -v /usr/lib64/libcuda.so:/usr/lib64/libcuda.so:ro,z \
  -v /usr/lib64/libcuda.so.1:/usr/lib64/libcuda.so.1:ro,z \
  -e NVIDIA_DRIVER_CAPABILITIES=compute,utility \
  -e HF_TOKEN="${HF_TOKEN:-}" \
  --device /dev/nvidia0 \
  --device /dev/nvidia-uvm \
  --device /dev/nvidiactl \
  vllm/vllm-openai:v0.10.2 \
  --model openai/gpt-oss-20b \
  --tensor-parallel-size 2 \
  --gpu-memory-utilization 0.80 \
  --max-model-len 16384 \
  --max-num-seqs 32 \
  --max-num-batched-tokens 8192 \
  --async-scheduling \
  --trust-remote-code \
  --no-enable-prefix-caching
```
```
BENCHMARK=v1 LIMIT=50 ./run_benchmark.sh v1_gpt-oss-20b
```
```
BENCHMARK=v2 LIMIT=50 ./run_benchmark.sh v2_gpt-oss-20b
```

## gpt-oss-120b

```
sudo podman run -it \
  --name vllm-gpt-oss-120b \
  --gpus all \
  --ipc=host \
  --rm \
  -p 7999:8000 \
  -v $(pwd)/vllm_models:/root/.cache/huggingface:Z \
  -v /usr/lib64/libcuda.so:/usr/lib64/libcuda.so:ro,z \
  -v /usr/lib64/libcuda.so.1:/usr/lib64/libcuda.so.1:ro,z \
  -e NVIDIA_DRIVER_CAPABILITIES=compute,utility \
  -e HF_TOKEN="${HF_TOKEN:-}" \
  --device /dev/nvidia0 \
  --device /dev/nvidia-uvm \
  --device /dev/nvidiactl \
  vllm/vllm-openai:v0.10.2 \
  --model openai/gpt-oss-120b \
  --tensor-parallel-size 2 \
  --gpu-memory-utilization 0.80 \
  --max-model-len 16384 \
  --max-num-seqs 32 \
  --max-num-batched-tokens 8192 \
  --async-scheduling \
  --trust-remote-code \
  --no-enable-prefix-caching
```
```
BENCHMARK=v1 LIMIT=50 ./run_benchmark.sh v1_gpt-oss-120b
```
```
BENCHMARK=v2 LIMIT=50 ./run_benchmark.sh v2_gpt-oss-120b
```

## llama33-70b

```
sudo podman run -v $(pwd)/models:/models:Z -p 7999:8080 -it --gpus all --rm ghcr.io/ggml-org/llama.cpp:server-cuda --port 8080 -m /models/Llama-3.3-70B-Instruct-Q5_K_M.gguf --no-mmap --ctx-size 8192 -ub 2048 -b 2048 --cache-ram 0
```
```
BENCHMARK=v1 LIMIT=50 ./run_benchmark.sh v1_llama33-70b
```
```
BENCHMARK=v2 LIMIT=50 ./run_benchmark.sh v2_llama33-70b
```
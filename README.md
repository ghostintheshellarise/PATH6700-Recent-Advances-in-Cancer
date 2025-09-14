# PATH6700-Recent-Advances-in-Cancer
My thesis for the fulfillment of the course

Name: Tse Ka-man
Student ID: Not applicable
Course ID: PATH6700
Course Name: Recent Advances in Cancer Biology

## Discuss the Roles of Immunohistochemistry in Human Cancer Diagnosis and Management

### 1.	Introduction
Immnuohistochemistry (IHC) refers to the application of immunostaining to identify specific antigens expressed by tissue cells.  This process exploits the specificity of binding between antigen-antibody(es) and allows us to distinguish cancerous cell type, identify stage of cancer development and devise potential treatment approach.  To illustrate the roles and impact of this approach to the prognosis of cancer, cholangiocarcinoma will be employed as a case study example.

### 2.	Background
Cholangiocarcinoma (CCA), also known as bile duct cancer, is a type of solid cancer that is composed of mutated epithelial cells  (Figure 1) .  It can infiltrate along the bile ducts either within (intrahepatic) or outside the liver (extrahepatic) or at the common hepatic and bile duct.

Most patients who suffer from this illness do not have overt risk factors unless they have previously shown signs of primary sclerosing cholangitis, a kind of chronic inflammation, and hepatitis B or C infection, contracted liver flukes, or had some liver malformations from birth .  Hence, most patients will not be identified early until late stage when signs such as abdominal pain, yellowish skin, weight loss, itching, and fever are showing.  

### 3.	Pathology of Cholangiocarcinoma
Cholangiocarcinoma shares many characteristics of an adenocarcinoma of epithelial cells lining the bile duct . However, the true origin is still uncertain and most propositions of cell origin are speculative.  Therefore, there is no immunohistological test that targets cholangiocarcinoma specifically. 

### 4.	Diagnosis
To diagnose cholangiocarcinoma is no different to other cancer types: blood test, imaging, and surgical exploration to extract samples for biopsy are employed. 

Currently, there is no specific blood test to differentiate cholangiocarcinoma from its closely related siblings such as hepatocellular carcinoma (HCC) or pancreatic cancer.  The common blood test is to test the level of Carcino-embryonic Antigen (CEA) and CA19-9 in serum and see if the level is elevated.  If the CEA level is high, it suggests the patient is having some types of cancer found in stomach, pancreas, lungs, breast, and medullary thyroid .  However, the CEA test is inconclusive to diagnose cancer or to be used as a screening test for early detection because other factors, such as heavy smoking, can raise the CEA level which in turn give false positive to the test.  For CA19-9, the test is primarily used to detect pancreatic cancer.  However, according to American Society of Clinical Oncology (ASCO) the CA19-9 test gives abnormal number of false negatives or false positives, hence ASCO warns against the use of CA19-9 as a screening tool for cancer .

Imaging is another approach commonly employed in cholangiocarcinoma detection or diagnosis.  Computed tomography (CT) scanning is usually employed in the diagnosis of cholangiocarcinoma.  Alternatively, Endoscopic retrograde cholangiopancreatography (ERCP) has been widely adopted as well. Although ERCP is an invasive procedure, its merits include the ability to obtain biopsy samples in the process .  However, the shortfall of these two imaging approaches is that the cancer mass has to reach certain threshold when the patient is already showing symptoms that are characteristic of cholangiocarcinoma. At that moment, the cancer is no longer in its early stage and efficacy of treatment options drops dramatically.

### 5.	Treatment
Cholangiocarcinoma is typically incurable when it is diagnosed and therefore most treatments, such as surgical resection, chemotherapy, radiation therapy, and stenting procedures, are palliative in nature .  Even when these interventions apply at the early stage of the cancer the 5-year survival rate is typically less than 25% for intrahepatic and less than 17% for extrahepatic type .  

Given the poor outcome once a patient is diagnosed with cholangiocarcinoma, it merits the development of more targeted diagnostic tool(s) and/or better treatment option(s). That is where immunohistochemistry comes into the picture.

### 6.	Analysis
#### 6.1 KEGG 
Kyoto Encyclopedia of Genes and Genomes (KEGG) database  has documented seven different types of cancers that has primary sites at liver or pancreas, namely Hepatocellular carcinoma (H00048), Hepatoblastoma (H02302), Hepatic angiosarcoma (H01557), Cholangiocarcinoma (H00046), Gallbladder cancer (H00047), Pancreatic cancer (H00019), and Pancreatic neuroendocrine tumor (H00045). 

From respective genetic profile annotated in KEGG database, Cholangiocarcinoma shares a lot of genetic mutations with other liver-/pancreas-related cancers except the mutations of the following: COX2 and c-Met.

Prostaglandin-endoperoxide synthase 2 (COX2, EC:1.14.99.1) , also known as cyclooxygenase-2, is an enzyme controlled by the PTGS2 gene  in human. Proto-oncogene tyrosine-protein kinase Met (c-Met or MET, EC: 2.7.10.1) , also called tyrosine-protein kinase Met or hepatocyte growth factor receptor (HGFR), is a protein controlled by the MET gene in humans  .  Both COX2 and MET are overexpressed in cholangiocarcinoma .

According to KEGG entries, COX2 is found in two signalling pathways while MET in fourteen signalling pathways.  By comparing these sixteen pathways with the forty pathways collected under Pathway in Cancer (HSA05200), we notice that two pathways of which MET is overexpressed overlaps with pathways found in two variant classes namely PI3K signalling (nt06214) and ERK signalling (nt06210) while COX2 does not have any overlap. From the pathways captured in KEGG entries, it is obvious MET is an upstream effector shared by 14 signalling pathways while COX2 is an end product so far down the 2 pathways it is in.  

Drugs Capmatinib and Tepotinib are designed to suppress the MET overexpression, however, it is not effective enough as there are another 8 pathways from respective PI3K signalling and ERK signalling pathway which can take up the role to continue the downstream signals and these alternative pathways will mitigate the efficacy of the drugs.  That is why it is hard to differentiate cholangiocarcinoma based on MET level alone if other cancers also show abnormal high level of metabolites from those pathways under these two variant classes and treatment effectiveness will also be impeded. 

On the other hand, COX2 (also PTGS2 as annotated in KEGG entries) only shows up in two distinct signalling pathways as a downstream product that do not share by other cancers.  COX2 is usually unexpressed under normal conditions, however,  its level is elevated during inflammation and it has been observed in inflammatory leukocytes .  So, testing antigens or metabolites in association with COX2 pathway(s) is more likely to give better signal when it is used in combination with other examinations to differentiate cholangiocarcinoma from other cancers.

#### 6.2	Literature Review
In order to expand the coverage beyond what KEGG can offer, relevant abstracts from journals will be collected from PubMed Central, a free-access repository maintained by National Institute of Health.  Network analysis will be used to analyze those abstracts based on the token dependency in each sentence to see how different entities of interest are connected.  This approach exploits the English grammar of which noun(s)/verb(s) which has Subject-Verb-Object (SVO) or Noun-phrase (NP) relationship will be first connected with each other at dependency parsing.  By aggregating tokens from each sentence to create a worldview graph, the relative importance of individual node, which is a biomedical entity here, can be obtained based on its unique network topology that suggests its relative importance in the context of ‘COX2’ and ‘cholangiocarcinoma’.

A total of 34 abstracts  is extracted based on keywords “COX2/COX-2” and “cholangiocarcinoma” from PubMed Central.  After cleaning up and preprocessing the abstracts into sentences , those abstracts generate a total of 101 sentences that are legitimate for further analysis.

From the analysis, certain genes/proteins happen more often together with COX2/COX-2 and play a pivotal role in cholangiocarcinoma according to the network topology.  For example, Interleukin 6 (IL-6), Vascular Endothelial Growth Factor-C (VEGF-C), Microsomal Prostaglandin E Synthase-1 (mPGES-1), Prostaglandin E2 receptor 1 (EP1), and Superoxide Dismutase 1 (SOD1) are all associated with COX2/COX-2 more often in current context.  

IL-6 is an interleukin that acts as a pro-inflammatory cytokine.  Cancer patients of late stage have higher levels of IL-6 in their blood, especially in patients who have pancreatic cancer .  The function of VEGF-C is to promote the growth of lymphatic vessels and it is suspected to promote tumor lymphangiogenesis and metastasis .  Although VEGC-C primarily acts on lymphatic vessels instead of bile duct, lymph containing VEGC-C drains into the lower hepatic nodes and the upper pancreatic lymph nodes from the lower bile duct   and an overspill of the VEGC-C effect may result in those genetically unstable cells to pick up the signal and act on it.  mPGES-1 is an enzyme encoded by PTGES gene.  The expression of this gene is induced by pro-inflammatory cytokine interleukin 1 beta (IL1B) and also by tumor suppressor protein TP53 that involves in TP53-induced apoptosis .  EP1 expression is rather limited in humans and it is usually found in human mast cells, pulmonary veins, keratinocytes, myometrium, and colon smooth muscle.  It also enhances the differentiation of T cell lymphocytes to the Th1 cell phenotype and thus the inflammatory responses .  SOD1 is one of the super-oxide dismutases responsible for destroying free super-oxide radicals in the body. SOD1 has been hypothesized to locate at the outer mitochondrial membrane (OMM) or the intermembrane space.  While mutant SOD1 has been observed to promote apoptosis in spinal cord mitochondria, SOD1 acts different in liver mitochondria when SOD1 is equally expressed in both .

### 7.	Discussion
From above analysis, it is apparent no single indicator can be used to identify cholangiocarcinoma and separate it from other cancers in liver and pancreas.  However, test on a collection of gene products which presents themselves at the same time may be a viable option to provide early detection of cholangiocarcinoma.  The rationale behind this suggestion has to do with the fact that these genetic products can only be found in digestive and/or duct-like tissues.  The probability that one or more of these products that are detected at the same time above certain threshold would be infinitesimally small.  If proper immunohistochemical agent(s) could be developed to detect these genetic products, we may have better tool to diagnose cholangiocarcinoma early and probably devise better treatment scheme that would help save more patients.

### 8.	Supplementary Note
Analysis is carried out using Python libraries with source materials collected from PubMed Central and KEGG database.  The two Jupyter notebooks can be accessed at https://github.com/ghostintheshellarise/PATH6700 with data files.


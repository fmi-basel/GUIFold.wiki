# Usage

## Quickstart

Main GUI window:



1. In a commandline window type:
    ```
    afgui.py
    ```

2. A window opens to create a first project. In the project name and path do not use spaces or special characters other than (_-/). After setting up the project, the main GUI window will open.

    <img src="imgs/main.png" alt="drawing" width="600"/>

3. Paste your sequences into the sequence input field `(3)` and click the `Read sequences` button. Sequences need to be in FASTA format without any special characters in the sequence name.

    For example:
    ```
    >WDPCP
    MRREFCWDAYSKAAGSRASSPLPRQDRDSFCHQMSFCLTELHLWSLKNTLHIADRDIGIYQYYDKKDPPATEHGNLEKKQKLAESRDYPWTLKNRRPEKLRDSLKELEELMQNSRCVLSKWKNKYVCQLLFGSGVLVSLSLSGPQLEKVVIDRSLVGKLISDTISDALLTDSFIILSFLAQNKLCFIQFTKKMESSDVNKRLEKLSALDYKIFYYEIPGPINKTTERHLAINCVHDRVVCWWPLVNDDAWPWAPISSEKDRANLLLLGYAQGRLEVLSSVRTEWDPLDVRFGTKQPYQVFTVEHSVSVDKEPMADSCIYECIRNKIQCVSVTRIPLKSKAISCCRNVTEDKLILGCEDSSLILYETHRRVTLLAQTELLPSLISCHPSGAILLVGSNQGELQIFDMALSPINIQLLAEDRLPRETLQFSKLFDASSSLVQMQWIAPQVVSQKGEGSDIYDLLFLRFERGPLGVLLFKLGVFTRGQLGLIDIIFQYIHCDEIYEAINILSSMNWDTLGHQCFISMSAIVNHLLRQKLTPEREAQLETSLGTFYAPTRPLLDSTILEYRDQISKYARRFFHHLLRYQRFEKAFLLAVDVGARDLFMDIHYLALDKGELALAEVARKRASDIDAESITSGVELLGPLDRGDMLNEAFIGLSLAPQGEDSFPDNLPPSCPTHRHILQQRILNGSSNRQIIDRRNELEKDICSGFLMTNTCNAEDGELREDGREQEIRDGGSLKMIHFGLV

    >INTU
    MASVASCDSRPSSDELPGDPSSQEEDEDYDFEDRVSDSGSYSSASSDYDDLEPEWLDSVQKNGELFYLELSEDEEESLLPETPTVNHVRFSENEIIIEDDYKERKKYEPKLKQFTKILRRKRLLPKRCNKKNSNDNGPVSILKHQSNQKTGVIVQQRYKDVNVYVNPKKLTVIKAKEQLKLLEVLVGIIHQTKWSWRRTGKQGDGERLVVHGLLPGGSAMKSGQVLIGDVLVAVNDVDVTTENIERVLSCIPGPMQVKLTFENAYDVKRETSHPRQKKTQSNTSDLVKLLWGEEVEGIQQSGLNTPHIIMYLTLQLDSETSKEEQEILYHYPMSEASQKLKSVRGIFLTLCDMLENVTGTQVTSSSLLLNGKQIHVAYWKESDKLLLIGLPAEEVPLPRLRNMIENVIQTLKFMYGSLDSAFCQIENVPRLDHFFNLFFQRALQPAKLHSSASPSAQQYDASSAVLLDNLPGVRWLTLPLEIKMELDMALSDLEAADFAELSEDYYDMRRLYTILGSSLFYKGYLICSHLPKDDLIDIAVYCRHYCLLPLAAKQRIGQLIIWREVFPQHHLRPLADSSTEVFPEPEGRYFLLVVGLKHYMLCVLLEAGGCASKAIGSPGPDCVYVDQVKTTLHQLDGVDSRIDERLASSPVPCLSCADWFLTGSREKTDSLTTSPILSRLQGTSKVATSPTCRRTLFGDYSLKTRKPSPSCSSGGSDNGCEGGEDDGFSPHTTPDAVRKQRESQGSDGLEESGTLLKVTKKKSTLPNPFHLGNLKKDLPEKELEIYNTVKLTSGPENTLFHYVALETVQGIFITPTLEEVAQLSGSIHPQLIKNFHQCCLSIRAVFQQTLVEEKKKGLNSGDHSDSAKSVSSLNPVKEHGVLFECSPGNWTDQKKAPPVMAYWVVGRLFLHPKPQELYVCFHDSVTEIAIEIAFKLFFGLTL

    >FUZZY
    MGEEGTGGTVHLLCLAASSGVPLFCRSSRGGAPARQQLPFSVIGSLNGVHMFGQNLEVQLSSARTENTTVVWKSFHDSITLIVLSSEVGISELRLERLLQMVFGAMVLLVGLEELTNIRNVERLKKDLRASYCLIDSFLGDSELIGDLTQCVDCVIPPEGSLLQEALSGFAEAAGTTFVSLVVSGRVVAATEGWWRLGTPEAVLLPWLVGSLPPQTARDYPVYLPHGSPTVPHRLLTLTLLPSLELCLLCGPSPPLSQLYPQLLERWWQPLLDPLRACLPLGPRALPSGFPLHTDILGLLLLHLELKRCLFTVEPLGDKEPSPEQRRRLLRNFYTLVTSTHFPPEPGPPEKTEDEVYQAQLPRACYLVLGTEEPGTGVRLVALQLGLRRLLLLLSPQSPTHGLRSLATHTLHALTPLL
    ```

4. All components will be listed in table `(5)`. In case of a standard job you do not need to change anything here.

5. In job settings `(6)` make sure `Workflow` is set to `full`. To submit to a cluster queue select `Submit to Queue` (requires [configuration](Installation.md/#setup-of-cluster-submission-template)). 

6. Press the `Run` button.

7. In case of queue submission a dialog with the automatically generated submission script will be shown (two dialogs in case of [split job setting](Installation.md/#automatically-splitting-a-job-into-cpu-and-gpu-parts)). This/these dialogs need to be confirmed.

8. The GUI will automatically switch to the `Log` tab `(3)` where progress is shown. 

9. Once the job has completed without errors, the `Evaluation` tab `(3)` will become available where confidence metrics and output models can be accessed. 

## Job settings (Input tab)

### Feature generation pipelines

The GUI provides access to the standard alphafold feature generation pipelines `full_dbs` and `reduced_dbs`. Alternatively, two additional protocols `colabfold_web` and `colabfold_local` are provided which are adapted from the protocol used by "colabfold". In all protocols, template search is done by the standard alphafold protocol (hhsearch or hmmsearch in combination with a query MSA from jackhmmer:uniref90 search in case of monomer and multimer pipelines). Sequence pairing in case of multimer predictions is done through the standard alphafold protocol (based on jackhmmer:uniprot search).

> [!NOTE]
> The colabfold protocols available in GUIFold, which constitute a mixture between the original "colabfold" and "alphafold" feature protocols are not benchmarked.

The feature pipeline can be switched in the `Feature pipeline` dropdown list in the job settings area `(6)`.

#### Summary of feature generation protocols:

`full_dbs`

Database     | Search tool
-----------: | ------------------:
uniref30     | hhblits
bfd          | hhblits
mgnify       | jackhmmer
uniref90     | jackhmmer
uniprot      | jackhmmer


`reduced_dbs`

Database     | Search tool
-----------: | ------------------:
uniref30     | jackhmmer
mgnify       | jackhmmer
small_bfd    | jackhmmer
uniref90     | jackhmmer
uniprot      | jackhmmer

`colabfold_web`

Database        | Search tool
--------------: | ------------------:
uniref30        | mmseqs (webserver)
colabfold_envdb | mmseqs (webserver) 
uniref90        | jackhmmer
uniprot         | jackhmmer

`colabfold_local`

Database        | Search tool
--------------: | ------------------:
uniref30        | mmseqs
colabfold_envdb | mmseqs
uniref90        | jackhmmer
uniprot         | jackhmmer


### Prediction pipelines

The following options can be selected in the `Workflow` dropdown menu in the job settings area `(6)`:

#### AlphaFold

See [link](https://github.com/google-deepmind/alphafold).

> [!Note]
> FastFold and Rosettafold pipelines were moved into a separate git branch and are not available in the main branch

### Workflows

The following options can be selected in the `Workflow` dropdown menu in the job settings area `(6)`:

#### `full`

Feature generation and prediction. 

#### `only_features`

Only features are generated. Requires only CPU.

#### `continue_from_features`

Continue a previous `only_features` job (feature pickle file needs to be in the expected location).

#### `batch_msas`

Calculate only features for all provided sequences. To ensure compatibility with both monomer and multimer jobs, all MSA and template searches are performed. Before running `batch_msas` sequenes can be split.

If more than about 10 MSAs are to be calculated it is recommended to use colabfold_local.

#### `first_vs_all`

Predict all provided sequences against the first sequence (binary interaction screening).

Before running this step, MSAs need to be generated with `batch_msas` (in this step also precomputed MSAs from other jobs can be collected). 

The exact folder with all precomputed MSAs needs to be defined in `Precomputed MSAs path`. e.g. `/path/to/project/batch_msas_job_name/features/colabfold_local`. If the same job name is used as for the `batch_msas` jobs, the `Precomputed MSAs path` can also be empty.

> [!Note]
> The maximum number of recycles is reduced to 3 by default when selecting this option (can be changed back in the `Advanced Settings` dialog).
> [Sequence splitting](#sequence-splitting) can be used if GPU memory is limiting


#### `all_vs_all`

Predict each sequence against all other sequences.

The exact folder with all precomputed MSAs needs to be defined in `Precomputed MSAs path`. e.g. `/path/to/project/batch_msas_job_name/features/colabfold_local`. If the same job name is used as for the `batch_msas` jobs, the `Precomputed MSAs path` can also be empty.

> [!Note]
> The maximum number of recycles is reduced to 3 by default when selecting this option (can be changed back in the `Advanced Settings` dialog).
> [Sequence splitting](#sequence-splitting) can be used if GPU memory is limiting

#### `first_n_vs_rest`

Predict all sequences against a set of N fixed sequences (in the order given in sequence input). When selecting this option, a dialog will apear that allows defining which number of sequences should be fixed. This can also be changed later in `Advanced job settings`. For example, when 10 sequences are given in the sequence input and `First N sequences` is set to 2, the first two sequences will be screened against the remaining 8 sequences.

The exact folder with all precomputed MSAs needs to be defined in `Precomputed MSAs path`. e.g. `/path/to/project/batch_msas_job_name/features/colabfold_local`. If the same job name is used as for the `batch_msas` jobs, the `Precomputed MSAs path` can also be empty.

> [!Note]
> The maximum number of recycles is reduced to 3 by default when selecting this option (can be changed back in the `Advanced Settings` dialog).
> [Sequence splitting](#sequence-splitting) can be used if GPU memory is limiting

#### `grouped_bait_vs_preys`

This workflow allows to perform multiple `first_vs_rest` or `first_n_vs_rest` screenings in one step. 

For example if you have multiple pulldown experiments will diffrent baits you can group the experiments in the sequence input field as follows:

```
>Protein1_bait_id1
sequence letters

>Protein2_prey_id1
sequence letters

>Protein3_prey_id1
sequence letters

>Protein1_bait_id2
sequence letters

>Protein2_prey_id2
sequence letters

>Protein3_prey_id2
sequence letters
```

The _bait or _prey suffix allows the pipeline to identify the sequence as bait or prey. the _idN suffix defines the experiment. You can also use longer experiment identifiers such as _my_experiment_1 etc. 

The exact folder with all precomputed MSAs needs to be defined in `Precomputed MSAs path`. e.g. `/path/to/project/batch_msas_job_name/features/colabfold_local`. If the same job name is used as for the `batch_msas` jobs, the `Precomputed MSAs path` can also be empty.

> [!NOTE]
> When sequences are split (see [Sequence splitting](#sequence-splitting)) the sequence tag would for example be >Protein1_bait_id1_split0. The _split0 suffix will be handled by the pipeline and not contribute to the expriment identifier.


#### `grouped_all_vs_all`

This workflow allows running grouped `all_vs_all`.

It is important to first run `batch_msas` with excalty the same sequence descriptions as to be used in the `grouped_all_vs_all` step.

The same syntax in the sequence description (following the > syumbol) as described above needs to be used except that only "prey" sequences are given. 

```
>Protein1_prey_id1
sequence letters

>Protein2_prey_id1
sequence letters

>Protein3_prey_id1
sequence letters

>Protein1_prey_id2
sequence letters

>Protein2_prey_id2
sequence letters

>Protein3_prey_id2
sequence letters
```

The exact folder with all precomputed MSAs needs to be defined in `Precomputed MSAs path`. e.g. `/path/to/project/batch_msas_job_name/features/colabfold_local`. If the same job name is used as for the `batch_msas` jobs, the `Precomputed MSAs path` can also be empty.

> [!NOTE]
> When sequences are split (see [Sequence splitting](#sequence-splitting)) the sequence tag would for example be >Protein1_bait_id1_split0. The _split0 suffix will be handled by the pipeline and not contribute to the expriment identifier.

### Relax output models

If the option `Run relax` in the job settings area `(6)` is chosen, the standard alphafold relaxation protocol based on openmm:amber is run.

### Advanced settings

When the button `Advanced settings` in the job settings area `(6)` is clicked, a separate dialog opens. This provides access to the following options:

`Force CPU` Run everything only on CPU<br/>
`Model preset` automatic (monomer/multimer pipeline is guessed from number of input sequences), monomer (only the first sequence will be predicted, no batch mode), multimer (a complex of all sequences will be predicted)<br/>
`Benchmark` [Alphafold option](https://github.com/google-deepmind/alphafold)<br/>
`Random seed` [Alphafold option](https://github.com/google-deepmind/alphafold)<br/>
`Num multimer predictions per model` [Alphafold option](https://github.com/google-deepmind/alphafold)<br/>
`Max template date` [Alphafold option](https://github.com/google-deepmind/alphafold)<br/>
`Max number recycles` Adjust the maximum number of recycles. The default is 20 for alphafold-multimer v2.3. Lowering the value can increase the speed.<br/>
`Model params` Select which AlphaFold model params to use (default is all)<br/>
`First N sequences` Number of sequences to fix when using the `first_n_vs_rest` `Workflow`. For example, when N=2, the first two sequences will be fixed.<br/>
`MSA pairing` Select between `paired` (default alphafold pipeline)  and `paired+unpaired`. In case of the latter, the unpaired sequences will be stacked below the paired sequences. In [link to publication](https://onlinelibrary.wiley.com/doi/10.1002/pro.4379) this has been reported to improve predictions in some cases.
`Max sequence length (batch)` The maximum allowed length of sequences in batch predictions. If this limit is exceeded the sequences will be split as described under [Sequence splitting](#sequence-splitting).
`Num. GPU` Number of GPUs used for parallelisation of batch prediction tasks (first_vs_all etc.)<br/>

### Sequence splitting

When `batch_msas` is selected, all sequences can be split when clicking the `Split sequences` button. This is inteded for pairwise batch predictions (first_vs_all, all_vs_all etc.) when GPU memory is limited. In the dialog, for pairwise predictions, choose a value that corresponds to half of the maximum sequence length that is still compatible with the available GPU memory. This setting can also be changed under `Advanced settings`. All sequences exceeding the defined threshold will be cut in the middle so usually the resulting chunks (and their combinations) will be (much) smaller than the defined limit. This procedure is not optimal and better ideas are welcome! However it makes sure that any pairwise combination will not exceed the limit.

In case of first_n_vs_rest or multiple baits in grouped_baits_vs_preys, the bait sequences cannot be split since they will be kept together in the prediction. You can still split the target sequences (use a sequence length limit where the total sequence length of the bait complex is subtracted) and manually merge the split bait sequences back into the original full sequences. 

## Log tab

This tab shows the progress and displays the log file content.

## Evaluation tab

After a prediction job, the GUIFold evaluation pipeline is automatically run. 

This step performs the following tasks:
- Generation of predicted aligned error (PAE) plots
- Generation of MSA coverage plots
- Alignment of output models on the longest sequences (for better comparison)
- Summary as HTML file (summary.html and summary_model_viewer.html in the `predictions` folder). The `summary_model_viewer.html` includes the 3Dmol viewer to display the models.

The `summary.html` file is displayed in the `Evaluation` tab and can be also opened in the standard browser of the OS when clicking the `Open in external browser` button.

The `Open results folder` button opens the job folder in the standard file manager of the OS.

The `Open output models in PyMOL` opens open-source PyMOL (installed as a dependency during the GUIFold installation) and loads all models found in the results folder. Two scenes (bottom left corner in the PyMOL window) are created to visualize the pLDDT confidence metric or show chains with different colors.

## Interaction screening

### Generation of features

For interaction screening workflows, features need to be precomputed. Paste all sequences to be used in interaction screening into the sequence input and choose `batch_msas` in the `Workflow` menu. For small screens, including < 10 sequences, the standard alphafold feature generation pipeline (or any other) can be used (e.g. `Feature pipeline` = `full_dbs`). In case of > 10 sequences it is recommended to change the `Feature pipeline` to `colabfold_local` to keep runtimes reasonable. MSA generation for ~1000 input sequences should not take longer than a few hours when using mmseqs with >=80 threads and precomputed database indices.  

### Predictions

There are different interaction screening workflows explained in the [Workflows](#Workflows) section. For binary screening of various potential binders against a fixed target (pulldown-like) choose the `first_vs_all` option in `Workflows`. This will run pairwise predictions of all input sequences against the first sequence. Set the `Precomputed MSAs path` to point to the directory of the `batch_msas` job (this can be the same directory where the prediction job is run). After running a `batch_msas` job, the prediction job can be run with the same `job_name`. Make sure the `Feature pipeline` is set to the same as in case of the `batch_msas` job. This is necessary to ensure that MSAs coming from different pipelines don't get mixed up during pairing (which happens at the prediction stage). There is an internal check in the script, and if precomputed MSAs are not matching the `Feature pipeline` set for the prediction job, an error will be raised.

### Evaluation

A `summary.html` file will be generated listing the best scoring models (from the 5 alphafold network models) for each pairwise predcition. This is shown as the starting page in the `Evaluation` tab. The full results of the individual predictions can be accessed through a dropdown menu.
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

Apart from AlphaFold, fastfold, or rosettafold can be chosen for prediction. All prediction pipelines use the features generated from the above described pipelines.

The following options can be selected in the `Workflow` dropdown menu in the job settings area `(6)`:

#### AlphaFold

See [link](https://github.com/google-deepmind/alphafold).

#### FastFold

This is a memory and speed optimized version based on OpenFold. See [link](https://github.com/hpcaitech/FastFold/). GUIFold currently uses the `add_iptm_in_heads` branch. 
> [!NOTE]
> Results can somewhat vary compared to AlphaFold.

#### RosettaFold

See [link](https://github.com/RosettaCommons/RoseTTAFold)

> [!NOTE]
> Features are used from the above described pipelines and not generated through the RosettaFold pipeline. This approach is not benchmarked.

### Workflows

The following options can be selected in the `Workflow` dropdown menu in the job settings area `(6)`:

#### `full`

Feature generation and prediction. 

#### `only_features`

Only features are generated. Requires only CPU.

#### `continue_from_features`

Continue a previous `only_features` job (feature pickle file needs to be in the expected location).

#### `batch_msas`

Calculate only features for all provided sequences. To ensure compatibility with both monomer and multimer jobs, all MSA and template searches are performed.

#### `first_vs_all`

Predict all provided sequences against the first sequence (binary interaction screening).
> [!Note]
> This option requires precalculated MSAs (e.g. from `batch_msas`).
> The maximum number of recycles is reduced to 3 by default when selecting this option (can be changed back in the `Advanced Settings` dialog).

#### `all_vs_all`

Predict each sequence against all other sequences.
> [!Note]
> This option requires precalculated MSAs (e.g. from `batch_msas`).
> The maximum number of recycles is reduced to 3 by default when selecting this option (can be changed back in the `Advanced Settings` dialog).

#### `first_n_vs_rest`

Predict all sequences against a set of N fixed sequences (in the order given in sequence input). When selecting this option, a dialog will apear that allows defining which number of sequences should be fixed. This can also be changed later in `Advanced job settings`. For example, when 10 sequences are given in the sequence input and `First N sequences` is set to 2, the first two sequences will be screened against the remaining 8 sequences.
> [!Note]
> This option requires precalculated MSAs (e.g. from `batch_msas`).
> The maximum number of recycles is reduced to 3 by default when selecting this option (can be changed back in the `Advanced Settings` dialog).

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

FastFold specific options:<br/>
`Num. GPU` Number of GPUs used for parallelisation<br/>
`Chunk size` [FastFold option](https://github.com/hpcaitech/FastFold/)<br/>
`Inplace` [FastFold option](https://github.com/hpcaitech/FastFold/)<br/>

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

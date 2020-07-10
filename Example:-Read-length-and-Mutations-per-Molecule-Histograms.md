The `readHistograms()` function in plotting tools creates a DataFrame from the histogram data that is written to the "_shapemapper_log.txt" file. This DataFrame has the following column names to easily plot this data:
* Modified_mutations_per_molecule
* Modified_read_length
* Mutation_count
* Read_length
* Untreated_mutations_per_molecule
* Untreated_read_length

The code below is an example of how to make plots using this function.
```python
# Read in log.txt file to get histograms as a DataFrame
hist = pt.readHistograms(samples[0]+"_shapemapper_log.txt")

# Create plot
fig, ax = plt.subplots(1,2, figsize=(20,7), sharey=True)

# Add Mutations per molecule to 1st axis
bins = 9
ax[0].plot(range(bins), hist["Untreated_mutations_per_molecule"][:bins], label = 'Untreated')
ax[0].plot(range(bins), hist["Modified_mutations_per_molecule"][:bins], label = 'Modified')
ax[0].set(title="Mutations Per Molecule",
          xlabel="Mutation Count",
          ylim=[0,1])
ax[0].legend(loc=1)

# Add Read Length Histogram to 2nd axis
width = 0.45
ax[1].bar(np.arange(bins)-width/2, hist["Untreated_read_length"][:bins], width, label = 'Untreated')
ax[1].bar(np.arange(bins)+width/2, hist["Modified_read_length"][:bins], width, label = 'Modified')
ax[1].set_xticks(range(bins))
ax[1].set_xticklabels(hist['Read_length'][:bins], rotation=45)
ax[1].set(title="Read Length Histogram",
          xlabel="Read Lengths");
ax[1].legend(loc=1);
```
![Histogram example](https://github.com/Weeks-UNC/JNBTools/blob/master/example-plots/read-length-mutation-count-histograms.png)
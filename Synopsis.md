```c
	
#include <nerveNet.h>

void net_add_neurons (network_t *net, int layer, int neuron, int number, float range);

network_t *net_allocate (int n, int i0, int i1 , ..., int i(n-1));

network_t *net_allocate_l (int n, int *list);

void net_begin_batch (network_t *net);

network_t *net_bload (char *filename);

int net_bsave (const char *filename, const network_t *net);

void net_compute (network_t *net, const float *input, float *output);

float net_compute_output_error(network_t *net, const float *target);

network_t *net_copy (const network_t *net);

void net_end_batch (network_t *net);

int net_fbprint (FILE *file, const network_t *net);

network_t *net_fbscan (FILE *file);

int net_fprint (FILE *file, const network_t *net);

void net_free (network_t *net);

network_t *net_fscan (FILE *file);

float net_get_momentum (const network_t *net);

int net_get_no_of_inputs (const network_t *net);

int net_get_no_of_layers (const network_t *net);

int net_get_no_of_outputs (const network_t *net);

float net_get_output_error(network_t *net);

float net_get_weight (const network_t *net, int to_layer, int from_neuron, int to_neuron);

void net_jolt (network_t *net, float factor, float range);

float net_get_learning_rate (const network_t *net);

network_t *net_load (char *filename);

void net_overwrite (network_t *dest, const network_t *src);

void net_randomize (network_t *net, float range);

void net_remove_neurons (network_t *net, int layer, int neuron, int number);

void net_reset_deltas (network_t *net);

int net_print (FILE *file, const network_t *net);

int net_save (const char *filename, const network_t *net);

void net_set_learning_rate (network_t *net, float rate);

void net_set_momentum (network_t *net, float momentum);

void net_set_weight (network_t *net, int to_layer, int from_neuron, int to_neuron , float weight);

void net_train (network_t *net);

void net_train_batch (network_t *net);
```
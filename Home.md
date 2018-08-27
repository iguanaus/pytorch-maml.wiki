Welcome to the pytorch-maml wiki!

8/25
Currently I am running this on ssh mit -> ssh gpuCluster -> main directory.

I had to change some of the login/register parameters.

Locally running: 

python maml.py maml-omniglot-5way-1shot-TEST --dataset omniglot --num_cls 5 --num_inst 1 --batch 1 --m_batch 32 --num_updates 15000 --num_inner_updates 5 --lr 1e-1 --meta_lr 1e-3 --gpu 0

Gives the error:
    AssertionError: Torch not compiled with CUDA enabled

On Server:

ImportError: No module named click

Installing collected packages: click

You are using pip version 10.0.0, however version 18.0 is available.
You should consider upgrading via the 'pip install --upgrade pip' command.


Needed to install this as a user: python -m pip install click==6.7 --user

ImportError: No module named setproctitle

python -m pip install setproctitle --user

Now, it is running. But I get the error of:
OSError: [Errno 2] No such file or directory: '../data/omniglot/images_evaluation'

Current run function on the cluster:
python src/maml.py maml-omniglot-5way-1shot-TEST --dataset omniglot --num_cls 5 --num_inst 1 --batch 1 --m_batch 32 --num_updates 15000 --num_inner_updates 5 --lr 1e-1 --meta_lr 1e-3 --gpu 2

Need to get the data source:

git clone https://github.com/brendenlake/omniglot

Put this in the same as the results folder.




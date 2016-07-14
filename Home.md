Welcome to the ToolboxToolbox wiki!

# Notes to self

Setting up fresh on EC2
cd /home/ubuntu
git clone https://github.com/benjamin-heasly/ToolboxToolbox.git
mkdir MATLAB
cp ToolboxToolbox/sampleStartup.m MATLAB/startup.m
matlab -nosplash -nodesktop -r "userpath('/home/ubuntu/MATLAB'),exit"
matlab
# it seemed to work, with "Resetting Matlab path."

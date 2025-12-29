# 🚀 Beginner's Guide to Running Calliope on Alliance Cluster

*A step-by-step guide for beginners*

## 📋 What You'll Learn
- How to access the Alliance cluster
- How to set up and run energy system models using Calliope
- How to manage computing jobs and get results
- How to troubleshoot common problems
---

## 🔑 Prerequisites
1. **Account Access**: You must have access to the Alliance cluster and be a member of the `def-amrowe` group
2. **SSH Client**: VS Code with Remote SSH, PowerShell, or PuTTY
3. **No model files needed**: Everything is included in Lahi's template!
---

## 🏁 Super Quick Start (2 Minutes!)

### Step 1: Connect to the Cluster

#### Option A: VS Code with Remote SSH (Recommended)
1. Install the "Remote - SSH" extension in VS Code
2. Press `Ctrl+Shift+P` and search for "Remote-SSH: Connect to Host"
3. Enter: `yourusername@narval.computecanada.ca`
4. Enter your password when prompted

#### Option B: Windows PowerShell
1. Press `Windows key + R`, type `powershell`, press Enter
2. Type: `ssh yourusername@narval.computecanada.ca`
3. Enter your password (it won't show as you type)

### Step 2: Run the Automated Setup
```bash
bash /home/lahi/projects/def-amrowe/lahi/BC_Model/setup_student_project.sh
```
*This copies ALL necessary files - complete Calliope model and 18 pre-configured scenarios*

### Step 3: Start Your Energy Model Run
```bash
# Navigate to your new project
cd ~/my_calliope_project  # (or whatever name you chose)

# Submit the master job - this runs everything automatically!
sbatch getScenariosAndModels.sh
```

### Step 4: Monitor and Get Results
```bash
# Check job status
squeue -u $USER

# When complete (may take several hours), your results are in:
ls CSV_Results/
```

**🎉 That's it! You just submitted 18 energy scenarios to run in parallel on the cluster!**

---

## 📚 Understanding What Just Happened

### The Workflow
When you ran `sbatch getScenariosAndModels.sh`, here's what happened automatically:

1. **Job 1 (getScenariosAndModels.sh)**: 
   - Reads `scenarios.yaml` (defines 18 different energy scenarios)
   - Runs `createScenariosAndModels.py` to generate individual model files
   - Creates `ScenarioNameAndModelName.txt` with all scenario names
   - Automatically submits Job 2

2. **Job 2 (run.sh)**: 
   - Runs all 18 scenarios in parallel using SLURM array jobs
   - Each scenario runs `runScenario.py` to produce CSV results
   - Results go to `CSV_Results/scenarioname_results/`

### Your Project Files
After setup, you have:
```
~/my_calliope_project/
├── getScenariosAndModels.sh     # 🎯 Master script (submit this one!)
├── createScenariosAndModels.py  # 🔧 Generates scenario files
├── scenarios.yaml               # 📝 Defines 18 scenarios
├── model.yaml                   # ⚡ Main Calliope energy model
├── run.sh                       # 🔄 Runs scenarios in parallel
├── runScenario.py              # 🐍 Runs one scenario
├── model_config/               # 📁 Model configuration files
├── logs/                       # 📋 Job output and error messages
└── CSV_Results/                # 📊 Your results appear here
```

### The 18 Pre-configured Scenarios
Your model includes scenarios like:
- `usimports_dummmyon_demand1` - US imports with dummy technology
- `selfsuff_storage_demand1` - Self-sufficient with storage
- `usimports_storage_demand2` - US imports with storage, demand scenario 2
- And 15 more combinations of imports/self-sufficiency, storage, and demand levels!

---

## 🖥️ Detailed Connection Guide

### Windows Users (Multiple Options)

#### Option 1: VS Code Remote SSH (Best for beginners)
1. Install "Remote - SSH" extension in VS Code
2. `Ctrl+Shift+P` → "Remote-SSH: Connect to Host"
3. Enter: `yourusername@beluga.computecanada.ca`
4. VS Code opens a remote session directly on the cluster!

#### Option 2: PowerShell (Built into Windows 10/11)
```bash
ssh yourusername@beluga.computecanada.ca
```

#### Option 3: PuTTY (Traditional method)
1. Download from: https://www.putty.org/
2. Hostname: `beluga.computecanada.ca`
3. Click "Open", enter username/password

### Mac/Linux Users
```bash
ssh yourusername@beluga.computecanada.ca
```

**About "bash" commands:**
When you see `bash script.sh`, you need to type the entire command including "bash". This tells Linux to run the script file.

---

## 📊 Monitoring Your Jobs

### Check Job Status
```bash
# See all your jobs
squeue -u $USER

# See details of a specific job
squeue -j 1234567  # Replace with your job ID
```

**Job States:**
- **PD** (Pending): Waiting in queue
- **R** (Running): Currently running  
- **CG** (Completing): Finishing up
- **CD** (Completed): Finished successfully

### Watch Progress in Real-Time
```bash
# Watch the master job that sets everything up
tail -f logs/get_scenarios.out

# Watch individual scenario progress (once they start)
ls logs/           # See all log files
tail -f logs/scenario_run_*.out

# Press Ctrl+C to stop watching
```

### Understanding the Output
```bash
# After jobs complete, check your results
ls CSV_Results/

# You'll see folders like:
# usimports_dummmyon_demand1_results/
# selfsuff_storage_demand2_results/
# etc.

# Each contains multiple CSV files:
ls CSV_Results/usimports_dummmyon_demand1_results/
# capacity.csv, energy_flow.csv, energy_production.csv, etc.
```

---

## 📥 Getting Your Results

### Download Results to Your Computer

#### From VS Code Remote SSH
- Right-click on the `CSV_Results` folder
- Select "Download..." 
- Choose where to save on your local computer

#### From Command Line
```bash
# Create a compressed archive of all results
tar -czf my_energy_results.tar.gz CSV_Results/

# Download using scp (run this on your LOCAL computer, not the cluster)
scp yourusername@beluga.computecanada.ca:~/my_calliope_project/my_energy_results.tar.gz .

# Extract on your local computer
tar -xzf my_energy_results.tar.gz
```

---

## 🔧 Troubleshooting

### Common Issues and Solutions

| Problem | What You See | Solution |
|---------|--------------|----------|
| **Permission denied** | "Cannot access /home/lahi/..." | Check: `groups` (you should see def-amrowe) |
| **Setup fails** | "Error copying files" | Make sure you're in the def-amrowe group |
| **Job fails immediately** | Job shows "FAILED" in `squeue` | Check: `cat logs/get_scenarios.err` |
| **No results after hours** | Empty CSV_Results folder | Check job logs: `ls logs/` then `cat logs/*.err` |
| **Out of memory** | "Killed" in job logs | Contact Lahi - may need more memory for large scenarios |

### Useful Commands
```bash
# Check if you're in the right group
groups

# See what's running
squeue -u $USER

# Cancel all your jobs (if something goes wrong)
scancel -u $USER

# Check your disk space
du -sh ~/*

# Test if Calliope works (for debugging)
source /home/lahi/projects/def-amrowe/lahi/my_calliope_0_6_10_wheels/calliope_env/bin/activate
python -c "import calliope; print('Calliope works!')"
```

---

## ⏱️ How Long Does It Take?

- **Setup**: 30 seconds
- **Master job (getScenariosAndModels.sh)**: 2-5 minutes
- **All 18 scenarios running in parallel**: 2-8 hours (depends on cluster queue and model complexity)

You can log out and check back later - jobs keep running!

---

## 🎯 Pro Tips

### Efficient Workflow
1. **Submit and wait**: The jobs run automatically, no babysitting needed
2. **Check periodically**: `squeue -u $USER` to see progress  
3. **Download when complete**: Use VS Code or scp to get results
4. **Clean up**: Archive old results to save space

### If You Want to Modify Scenarios
1. **Edit scenarios.yaml**: Add/remove/modify scenario definitions
2. **Rerun**: `sbatch getScenariosAndModels.sh` automatically picks up changes
3. **Advanced**: Modify files in `model_config/` for different model assumptions

---

## 🆘 Getting Help

- **Technical cluster issues**: Alliance support
- **Account/group problems**: Your supervisor  
- **Calliope/model questions**: Lahi or research group
- **This guide**: Check with Lahi for updates

---

## 📖 What's Next?

Once you're comfortable with the basics:
1. **Analyze results**: Use Excel, Python, or R to analyze the CSV files
2. **Modify scenarios**: Edit scenarios.yaml for your research questions
3. **Understand the model**: Explore the files in model_config/
4. **Advanced usage**: Learn to modify the Calliope model itself

---

*🎉 Congratulations! You're now running sophisticated energy system models on one of Canada's most powerful computing clusters!*

**Your results will help answer important questions about:**
- Energy self-sufficiency vs imports
- Role of energy storage
- Different demand scenarios  
- Technology mix optimization
- And much more!
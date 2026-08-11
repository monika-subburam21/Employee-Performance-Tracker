# Employee-Performance-Tracker

Problem Statement: The goal of this project is to automate employee performance reviews using a large 
language model. Rather than manually writing assessments, an HR manager or team lead inputs 
structured performance data for an employee, and the system generates a comprehensive, structured 
review report — including an overall rating, key strengths, goal achievement percentage, and 
personalized training suggestions. 

Tech Stack & Architecture: The system is built as an end-to-end LLM inference pipeline where 
structured employee data is formatted into a prompt and passed to a locally loaded instruction-tuned 
language model to generate a professional HR-style report. 

Models & Techniques Used: 
● Qwen2.5-3B-Instruct (Hugging Face): The model takes a structured HR prompt and generates 
up to 800 tokens of analysis covering four specific sections. 
● Prompt Engineering : The employee's data (goals, achievements, KPIs, feedback, attendance, 
skills, improvement areas) is formatted into a structured prompt that instructs the model to act as 
an HR performance analyst and return exactly four outputs: overall rating, key strengths, goal 
achievement %, and training suggestions. 
● Text Generation with Sampling : Inference uses controlled, natural-sounding output while 
avoiding purely deterministic responses. 
● Report Export : The generated review is optionally saved as a .txt file named after the employee 
and performance period. 

Workflow: 
1. Load model — pull Qwen2.5-3B-Instruct from Hugging Face, initialize in float16 on GPU 
2. Collect inputs — prompt user to enter employee name, department, role, period, goals, 
achievements, KPIs, feedback, attendance, skills, and improvement areas 
3. Build HR prompt — structure all inputs into an analyst-style prompt requesting four specific 
sections 
4. Run LLM inference — tokenize, generate up to 800 tokens (temp=0.7, top_p=0.9), decode and 
strip prompt from output 
5. Display & save — print formatted review to console, optionally export as a .txt file 


Output : 
● Overall Rating: Exceeds Expectations 
● Key Strengths: quick learner with strong coding skills, thoughtful questioning and collaboration, 
effective communication and presentation 
● Goal Achievement: 95% all 5 objectives met or exceeded (2 ML projects, framework learning, 
model optimization, documentation, team presentations) 
● Training Suggestions: deep learning theory, code optimization techniques, structured 
problem-solving, time estimation for complex tasks, exposure to production deployment 
processes 
● Report saved as: performance_review_nithya_Q1_2026.txt

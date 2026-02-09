Welcome to the ResumeGen wiki!

ResumeGen is a CLI tool that converts your global profile info and a messy job description into a customizable YAML file ready to be directly fed into [RenderCV](https://github.com/rendercv/rendercv). The purpose is to both save time manually creating resumes and to tailor resumes directly to the job description based on your background.

How it works:
* Create a global `profile.yaml` file that consists of info that is relevant to a resume
   * Education
   * Experiences (jobs, research, internships)
   * Projects
   * Skills
* Copy the job description. Simply go the webpage of the job description and `ctrl + a` and `ctrl + c`. Messy descriptions are okay.
* Paste the job description into a .txt file
* Call the CLI tool, providing your `profile.yaml` and `job.txt`files
* Analyze the output (`resume.yaml`) and make any needed changes (styling, grammar, wording)
* Feed the `resume.yaml` directly into `rendercv`. The yaml file will already be in expected `rendercv` format




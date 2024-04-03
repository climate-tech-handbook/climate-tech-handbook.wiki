# Prerequisites
- Ensure you have Python 3.x installed on your machine.
- Install the pandas and openai Python packages if you haven't already. You can install these packages using pip:
pip install pandas openai.

# Step-by-step instructions
1. API Key Setup: Securely store your OpenAI API key in a safe place. Do not hard-code it in your scripts. Consider using environment variables for enhanced security.
2. Data Preparation: Ensure your CSV file, named podcasts_overview.csv, is formatted correctly with at least two columns: URL and Overview. This file should be placed in a folder named csv at your project's root.
3. Script Overview: The provided script loads the podcast overview data, uses ChatGPT to classify each overview into one of several predefined topics, and then saves the updated dataset with the topics assigned to each podcast overview.
4. Understanding the Function classify_overview: This function takes a podcast overview as input and sends it to the ChatGPT model specified (in this case, gpt-4-1106-preview). It formats the input as a prompt to classify the overview into predefined tags and returns the selected tag.
5. Parameters Explained:
  - temperature: Controls randomness in the output. A higher value produces more varied results.
  - max_tokens: The maximum length of the generated response.
  - top_p: Controls diversity via nucleus sampling: 0.5 means half of all likelihood-weighted options are considered.
  - frequency_penalty and presence_penalty: Adjusts the likelihood of repeated content in the output.
6. Error Handling: The try-except block in the classify_overview function is designed to catch and print any errors that occur during the API request. This is crucial for debugging and ensuring the script doesn't stop abruptly if an error occurs.
7. Applying the Function: The script applies the classify_overview function to each row in the DataFrame, creating a new column named Topic with the classified tags.
8. Saving the Results: After classification, the script saves the DataFrame with the new Topic column to a new CSV file named updated_file_gpt4_new.csv. Ensure you have written permissions to the target directory.


***
## The structure of response
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/6f3b00a5-bed8-489d-8eeb-2732ca3cf69a)

## How to integrate the code into our application?

Official api       https://platform.openai.com/docs/api-reference?lang=python

# How do we use chatGPT for categorizing the overview of podcasts?
python`import pandas as pd
from openai import OpenAI

# Load your CSV file
df = pd.read_csv('csv/podcasts_overview.csv')

# Assuming you have your API key for OpenAI, don't upload it to anywhere
client = OpenAI(api_key="your_api_key")

def classify_overview(overview):
    try:
        # This code is for v1 of the openai package: pypi.org/project/openai
        response = client.chat.completions.create(
            model="gpt-4-1106-preview", # model
            messages=[
                {
                    "role": "user",
                    "content": f"For this content: \"{overview}\".\n Choose one tag for it. The tags are: \"Biochar Production,Bioplastics,Coastal Wetland Restoration,Distributed Energy Storage,Distributed Solar Photovoltaics,Efficient Aviation,Geothermal Power,Improved Manure Management,Multistrata Agroforestry,Onshore Wind Turbines,Reduced Food Waste,Solar Hot Water,Temperate Forest Restoration,Tropical Forest Restoration,Water Distribution Efficiency.\"\n\nJust response the tag name"
                }
            ],
            temperature=1,
            max_tokens=25,
            top_p=1,
            frequency_penalty=0,
            presence_penalty=0)

        return response.choices[0].message.content
    except Exception as e:
        print(f"Error: {e}")
        return "Error"

# Apply the function to each overview
df['Topic'] = df['Overview'].apply(classify_overview)

# Save the updated DataFrame to a new CSV file, check it!
df.to_csv('csv/updated_file_gpt4_new.csv', index=False)
`

The format of CSV file looks like, make sure you have URL, Overview columns:
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/19844266-acc4-49d5-8f8a-56d9298a1891)
Some parameters we can play around with:
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/7558fef0-61c3-4cb5-a74f-a34285c09527)

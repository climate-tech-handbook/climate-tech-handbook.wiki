# Prerequisites

Before beginning, ensure you have completed the following prerequisites:
- Ensure **Python 3.x** is installed on your machine.
- Install the `pandas` and `openai` Python packages if you haven't already. Use pip to install these packages:


# Step-by-Step Instructions

## 1. **API Key Setup**
 - Securely store your OpenAI API key in a safe place to avoid hard-coding it in your scripts. Consider using environment variables for enhanced security.

### 1.1 Get your API key
- Go to the official site of OpenAI.
[OpenAI API](https://platform.openai.com/docs/overview)
- Hit the sidebar, then go into the API Keys page.  

![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/b462cece-c33c-4c63-bf20-ef25b103ef11)
- Create your secret key, save it in your local machine! ;). 

![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/547e98db-15d9-46bc-b65d-a4a9231d9e9b)


## 2. **Data Preparation**
 - Ensure your CSV file, named `podcasts_overview.csv`, is formatted correctly with at least two columns: `URL` and `Overview`. This file should be placed in a folder named `csv` at your project's root.

## 3. **Script Overview**
 - The provided script loads the podcast overview data, uses ChatGPT to classify each overview into one of several predefined topics, and then saves the updated dataset with the topics assigned to each podcast overview.

## 4. **Understanding the Function `classify_overview`**
 - This function takes a podcast overview as input and sends it to the ChatGPT model specified (in this case, `gpt-4-1106-preview`). It formats the input as a prompt to classify the overview into predefined tags and returns the selected tag.

## 5. **Parameters Explained**
 - `temperature`: Controls randomness in the output. A higher value produces more varied results.
 - `max_tokens`: The maximum length of the generated response.
 - `top_p`: Controls diversity via nucleus sampling: 0.5 means half of all likelihood-weighted options are considered.
 - `frequency_penalty` and `presence_penalty`: Adjusts the likelihood of repeated content in the output.

## 6. **Error Handling**
 - The try-except block in the `classify_overview` function is designed to catch and print any errors that occur during the API request. This is crucial for debugging and ensuring the script doesn't stop abruptly if an error occurs.

## 7. **Applying the Function**
 - The script applies the `classify_overview` function to each row in the DataFrame, creating a new column named `Topic` with the classified tags.

## 8. **Saving the Results**
 - After classification, the script saves the DataFrame with the new `Topic` column to a new CSV file named `updated_file_gpt4_new.csv`. Ensure you have written permissions to the target directory.

---

# How to Integrate the Code into Our Application?

Refer to the official API documentation at [OpenAI API Documentation](https://platform.openai.com/docs/api-reference?lang=python) for more details on integration.

# Using ChatGPT for Categorizing Podcast Overviews

```python
import pandas as pd
from openai import OpenAI

# Load your CSV file
df = pd.read_csv('csv/podcasts_overview.csv')

# Assuming you have your API key for OpenAI, don't upload it anywhere
client = OpenAI(api_key="your_api_key")

def classify_overview(overview):
  try:
      response = client.chat.completions.create(
            model="gpt-3.5-turbo",
            messages=[
            {
              "role": "system",
              "content": "You are an advisor for a website called The Climate Tech Handbook. Your task is to help job seekers find a podcast episode that corresponds to a solution to climate change based on the Project Drawdown solutions framework.\n\nYou will be provided a description of the podcast. Based on the podcast description, you will name the correct Project Drawdown solution that best matches the content of the podcast episode.\n\nIf there is no exact solution, respond with NONE.\n\nHere is the full list of Project Drawdown solutions to the climate change crisis.\n\n\"Abandoned Farmland Restoration\nAlternative Cement\nAlternative Refrigerants\nBamboo Production\nBicycle Infrastructure\nBiochar Production\nBiogas for Cooking\nBiomass Power\nBioplastics\nBuilding Automation Systems\nBuilding Retrofitting\nCarpooling\nClean Cooking\nCoastal Wetland Protection\nCoastal Wetland Restoration\nComposting\nConcentrated Solar Power\nConservation Agriculture\nDistributed Energy Storage\nDistributed Solar Photovoltaics\nDistrict Heating\nDynamic Glass\nEfficient Aviation\nEfficient Ocean Shipping\nEfficient Trucks\nElectric Bicycles\nElectric Cars\nElectric Trains\nFamily Planning and Education\nFarm Irrigation Efficiency\nForest Protection\nGeothermal Power\nGrassland Protection\nGreen and Cool Roofs\nGrid Flexibility\nHigh-Efficiency Heat Pumps\nHigh-Performance Glass\nHigh-Speed Rail\nHybrid Cars\nImproved Aquaculture\nImproved Cattle Feed\nImproved Fisheries\nImproved Manure Management\nImproved Rice Production\nIndigenous Peoples’ Forest Tenure\nInsulation\nLandfill Methane Capture\nLED Lighting\nLow-Flow Fixtures\nMacroalgae Protection and Restoration\nManaged Grazing\nMethane Digesters\nMethane Leak Management\nMicro Wind Turbines\nMicrogrids\nMultistrata Agroforestry\nNet Zero Buildings\nNuclear Power\nNutrient Management\nOcean Power\nOffshore Wind Turbines\nOnshore Wind Turbines\nPeatland Protection and Rewetting\nPerennial Biomass Production\nPerennial Staple Crops\nPlant-Rich Diets\nPublic Transit\nRecycled Metals\nRecycled Paper\nRecycled Plastics\nRecycling\nReduced Food Waste\nReduced Plastics\nRefrigerant Management\nRegenerative Annual Cropping\nSeafloor Protection\nSeaweed Farming\nSilvopasture\nSmall Hydropower\nSmart Thermostats\nSolar Hot Water\nSustainable Intensification for Smallholders\nSystem of Rice Intensification\nTelepresence\nTemperate Forest Restoration\nTree Intercropping\nTree Plantations (on Degraded Land)\nTropical Forest Restoration\nUtility-Scale Energy Storage\nUtility-Scale Solar Photovoltaics\nWalkable Cities\nWaste to Energy\nWater Distribution Efficiency\"\n\nChoose the most relevant solution for the podcast overview. \nJust respond with the Drawdown solution name. If there is no exact (1:1) corresponding solution for this overview, respond with [NONE].\n\nBefore you respond, please double-check your answer to ensure it is included in the Dropdown solutions and meets my requirements! If NOT, please revise your response.\n\n\n\n"
            },
            {
              "role": "user",
              "content": f"This is the overview of a podcast, for this content: \"{overview}\".\n\nChoose the most relevant solution for it. The solutions are the Drawdown solutions I provided. \nJust respond with the Drawdown solution name. If there is no exact (1:1) corresponding solution for this overview, respond with [NONE]."
            }
            ],
            temperature=1,
            max_tokens=106,
            top_p=1,
            frequency_penalty=0,
            presence_penalty=0
            )
      return response.choices[0].message.content
  except Exception as e:
      print(f"Error: {e}")
      return "Error"

# Apply the function to each overview
df['Topic'] = df['Overview'].apply(classify_overview)

# Save the updated DataFrame to a new CSV file
df.to_csv('csv/updated_file_gpt4_new.csv', index=False)

```
Ensure you replace placeholders (like `"your_api_key"`) with actual values where necessary.

# The structure of the response. 📚
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/5aed288c-f830-4717-9ece-0847a0f92be3)

# How to get the code? 🤔
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/762e3909-5bd1-4d23-a0c4-547e5f1ea353)

# The csv file format. 🦾
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/2358a972-a1d4-4426-bccb-0183048a191c)

# Parameters we could play with 🎠
![image](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/97133994/76c8449c-0179-43df-836b-fa0f53e64b18)




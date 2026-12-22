### ProfessionScraper
* **Description:** Dynamically scans active profession windows on the 2.5.3 client (supporting standard trade skills and Enchanting's legacy `CraftFrame`) and exports every known recipe, with its ID and reagents, as tab-separated text for Google Sheets.
* **How to Use:**
  1. Place the folder into `Interface\AddOns\` ensuring the folder name and `.toc` match (`ProfessionScraper`).
  2. Open any profession window in-game (e.g., Blacksmithing, Alchemy, or Enchanting).
  3. Type `/pscrape` in chat to scan the open window. Filters are cleared and collapsed categories expanded so no recipe is missed. If it reports reagent names that were not loaded yet, run it again after a few seconds.
* **Known Issues & Gotchas:**
  * **API Split:** Enchanting utilizes the legacy `CraftFrame` (`GetNumCrafts()`, `GetCraftInfo()`) instead of the standard `TradeSkillFrame` API. Mixing these up returns zero entries.
  * **Global Table Namespace:** Data files loaded via `.toc` must register into globally accessible tables or shared addon namespaces (`ns`), or lookup failures will occur if keys differ from localized strings.
<img width="932" height="560" alt="image" src="https://github.com/user-attachments/assets/900287a5-4186-42d7-8e96-fd6bf427959c" />

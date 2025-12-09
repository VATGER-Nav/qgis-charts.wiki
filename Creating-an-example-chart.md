# Creating DKB Chart

<img src="https://github.com/user-attachments/assets/75a9d935-fb49-49cb-ab85-8d440be99275" />

***

**The layers can always be duplicated from the previous charts if needed:**

1. <img width="418" height="304" alt="image" src="https://github.com/user-attachments/assets/c8efb189-6eec-4c31-8c66-e39d9ee496e0" />
2. <img width="456" height="569" alt="image" src="https://github.com/user-attachments/assets/80987ece-d0cb-4138-aaa0-ea9782a73e9e" />
3. <img width="346" height="223" alt="image" src="https://github.com/user-attachments/assets/44e6d173-fbd5-4e42-ad36-bdf0ded977ef" />
4. <img width="314" height="206" alt="image" src="https://github.com/user-attachments/assets/6c5c524e-029e-4b06-9997-da70328f8280" />

***

**The project relies on the virtual layers, that use SQLite to query the geometry data from various source files:**

5. <img width="604" height="788" alt="image" src="https://github.com/user-attachments/assets/24fd6896-e5f7-48b1-a4e9-b54d0c263eec" />
6. <img width="770" height="765" alt="image" src="https://github.com/user-attachments/assets/f7f3eb7c-0f6b-46c8-b6b6-5476c963c62d" />

When using a virtual layer, QGIS tries to query all the geometries with every scale/zoom/pan change. So please use simple filters, as it can effect the work flow drastically. Avoid `IN` statements with long lists of elements to filter. If list filtering is inevitable - create auxiliary .csv table and join the tables matching on the desired designators.

Click add (even if the layer already exist):

7. <img width="770" height="765" alt="image" src="https://github.com/user-attachments/assets/79b24b31-4cda-48a8-a75d-3d951d8db44b" />
8. <img width="718" height="716" alt="image" src="https://github.com/user-attachments/assets/b3943b32-8b93-4627-9b8c-3e491d9f22c2" />

***

**Open the layout manager and create new layout. Use one of the specific templates provided in `templates` folder (1:1, 2:3, etc.):**

9. <img width="369" height="151" alt="image" src="https://github.com/user-attachments/assets/8c6702eb-df93-4b9d-9764-55f0cb758a5c" />
10. <img width="427" height="519" alt="image" src="https://github.com/user-attachments/assets/a262b566-3813-412f-a10d-354cb6109ea6" />
11. <img width="1161" height="1146" alt="image" src="https://github.com/user-attachments/assets/de356319-5151-48c1-91c8-ea79d04d72de" />

**Move the map view to the desired place. Don't forget to unlock the item and the layers beforehand:**

12. <img width="221" height="393" alt="image" src="https://github.com/user-attachments/assets/a4a20f11-c92d-4e90-b1ae-fb238fe66ed9" />
13. <img width="418" height="657" alt="image" src="https://github.com/user-attachments/assets/daa31854-23af-4a8e-9f1f-2ba193e4beeb" />
14. <img width="405" height="573" alt="image" src="https://github.com/user-attachments/assets/1b5809b6-68a9-4840-ae8f-84b932241b7b" />
15. <img width="1129" height="1137" alt="image" src="https://github.com/user-attachments/assets/255bb64e-ce4e-4df8-9cb4-9cf93e8728ea" />

You may adjust the scale in the item properties. Afterwards don't forget to lock the item again (**not the layers!**). The layout is ready.

16. <img width="396" height="392" alt="image" src="https://github.com/user-attachments/assets/43570711-3573-4f44-ba45-86d60b2906a7" />
17. <img width="401" height="291" alt="image" src="https://github.com/user-attachments/assets/ce01227c-400e-41f0-941a-9acb8590b37a" />

***

**Return back to the map editor. Enter the scale of the map view you have just entered and lock it:**

18. <img width="859" height="159" alt="image" src="https://github.com/user-attachments/assets/88b70b8f-b2c4-4bec-b0fb-947bbaa97d52" />

Now the text and symbol elements won't be scaled when you zoom in. Turn the label highlight on, to see the boundaries of the labels:

19. <img width="626" height="259" alt="image" src="https://github.com/user-attachments/assets/a8e964bb-eae8-4455-825d-f32f3d055015" />

The boundaries won't be shown if the lable is not pinned or moved in any way. You can move the labels (and callout lines) with the move tool:

20. <img width="466" height="155" alt="image" src="https://github.com/user-attachments/assets/9964c09c-4147-49f1-8a98-c37d61bfae21" />

Try to avoid any overlappings with other elements on the map:

21. <img width="952" height="964" alt="image" src="https://github.com/user-attachments/assets/eda61d2e-d036-448e-a68d-90b7fd266df7" />

***

**By themselves the labels can't be duplicated. You are also not allowed to have duplicate geometry data in the layers. If you still want to create a duplicate for a certain label, you have to define a new layer with the same geometry:**

22. <img width="226" height="139" alt="image" src="https://github.com/user-attachments/assets/e5577287-0e17-4b59-95c9-4b47ab6af634" />
23. <img width="770" height="765" alt="image" src="https://github.com/user-attachments/assets/7e502930-2360-481c-bf09-07e6ae5f750b" />
24. <img width="964" height="994" alt="image" src="https://github.com/user-attachments/assets/9545d9fc-601d-4e77-a4cb-ee7336e3ed58" />

When creating duplicate sectors, don't forget to make the duplicates invisible! Use the invisible style in the Layer Styling tab:

25. <img width="772" height="951" alt="image" src="https://github.com/user-attachments/assets/014044e4-f430-46d0-acec-fff4dbcd06c6" />
26. <img width="834" height="984" alt="image" src="https://github.com/user-attachments/assets/157eec2d-d449-463b-bbf3-606af20f915f" />

Two labels side by side don't look pretty, isn't it? That's why the labels are designed to be stacked. In the Layer Styling tab, you can select individual styles for all the elements contained in the layer.

27. <img width="752" height="532" alt="image" src="https://github.com/user-attachments/assets/d70fc84e-38f5-42b5-846b-6dc2504e87a8" />

There are multiple label styles provided with QGIS Project:

- `primary` is a default style for the primary sectors
- `primary_upperonly` is a variation with only an upper level
- `adjacent` is a default style for the adjacent sectors
- `adjacent_upperonly` is a variation with only an upper level
- `adjacent_prim_lower` is a variation for the adjacent sectors located under the primary sectors (more space between level and designator)
- `adjacent_prim_upper` is a variation for the adjacent sectors located over the primary sectors (more space between level and designator)

28. <img width="752" height="1103" alt="image" src="https://github.com/user-attachments/assets/ae4616dd-8eff-4e02-b659-1b913dc0fe38" />

To apply the style to an individual sectors use filter:

29. <img width="750" height="200" alt="image" src="https://github.com/user-attachments/assets/31a8f4a5-8062-4ded-ade4-746fc234a22c" />
30. <img width="905" height="695" alt="image" src="https://github.com/user-attachments/assets/44938b86-1d2e-4360-9108-080717f324bd" />

Now you can stack the labels. Please follow the spacing convections:
- lower border has to touch the line over the level)
    - <img width="400" src="https://github.com/user-attachments/assets/95214fe5-54fe-424b-9374-e8a3fdd877a5" />
    - <img width="400" src="https://github.com/user-attachments/assets/0ac3579e-f865-44cf-a580-88e8096ecb39" />
- the levels have to be centered
    - <img width="400" src="https://github.com/user-attachments/assets/3b47bf24-40e0-4893-855a-9220a7af7f00" />
- exception: if an adjacent sectors is over the primary sector, leave a tiny bit of space between the line and the border
    - <img width="500" src="https://github.com/user-attachments/assets/71e6488e-1268-47d4-a432-1f1c48e9b882" />

***

The adjacent layers are created with the same principle as the primary ones. Try to put the labels as nice as you can to avoid clutter:

31. <img width="1251" height="861" alt="image" src="https://github.com/user-attachments/assets/9ae6ff47-840d-478d-8016-faf1dde4e50e" />

```sql
SELECT * FROM gng WHERE
		name LIKE 'KNG_'
	OR	name LIKE 'KTG_'
	OR	name LIKE 'PSA_'
	OR	name LIKE 'STG_'
	OR	name LIKE 'LBU_'
	OR	name = 'DFAS5'
	OR	name = 'EDMMNDG'
	OR	name = 'EDMMWLD'
	OR	name = 'EDMMALB'
	OR	name IN (
		'HAB1',
		'HAB3',
		'HAB4',
		'TGO132'
	)
```

***

## Special cases

Unfortunately the structure of the sector DKB doesn't make creation of the chart easier. Some labels has to be duplicated, some completely renamed.

- STG1:

<img src="https://github.com/user-attachments/assets/25973e6c-0ee0-43fa-944f-e3c5dfaaf335" />

- Custom rule and expression for the sector TGO:

<img src="https://github.com/user-attachments/assets/dcb015f8-bd2f-4c93-a884-67aac4520ae1" />

- Custom rule and expression for the sector DFAS5:

<img src="https://github.com/user-attachments/assets/fee578d0-b997-42d2-b9c6-e4323b1bad30" />

***

Sector HAB2 is the most tricky one on the chart. It covers simultaneously at least 7 sectors under it, and that's why I had to create a special layer with 7 instances of the same sector, to duplicate it's label 7 times. Unfortunately, a query for such a layer does not look pretty:

```sql
WITH dataset AS (
    SELECT name, level_lower, level_upper, geometry
    FROM gng
    WHERE name = 'HAB2'
)

SELECT '1' AS id, dataset.* FROM dataset
UNION ALL
SELECT '2' AS id, dataset.* FROM dataset
UNION ALL
SELECT '3' AS id, dataset.* FROM dataset
UNION ALL
SELECT '4' AS id, dataset.* FROM dataset
UNION ALL
SELECT '5' AS id, dataset.* FROM dataset
UNION ALL
SELECT '6' AS id, dataset.* FROM dataset
UNION ALL
SELECT '7' AS id, dataset.* FROM dataset
```

The attribute `id` has to be unique for each geometry, otherwise you won't be able to place the individual labels.

<img src="https://github.com/user-attachments/assets/2016f73e-d8f7-4ab1-b017-6fafbd892a9f" />

Same applies to the FRK sector, but at least there's not much instances to add, only 5.

***

All the EDMM sectors have no designators after the name in the database. The sectors over SWA can be combined from GND to FL315.

<img width="1379" height="863" alt="image" src="https://github.com/user-attachments/assets/6e747830-9b67-454c-b1db-00c3aa509fa3" />

For that purpose, I had to modify the query slightly:

```sql
SELECT * FROM gng WHERE
		name LIKE 'KNG_'
	OR	name LIKE 'KTG_'
	OR	name LIKE 'PSA_'
	OR	name LIKE 'STG_'
	OR	name LIKE 'LBU_'
	OR	name = 'DFAS5'
	OR	name IN (
		'HAB1',
		'HAB3',
		'HAB4',
		'TGO132'
	)
UNION ALL
SELECT * FROM gng WHERE
		name IN ('EDMMNDG', 'EDMMWLD', 'EDMMALB')
	AND	level_upper = 245
```

Custom rule and expression for the EDMM sectors:

<img src="https://github.com/user-attachments/assets/0124ff81-3a5f-4d08-8db1-0873a8eb15f4" />

The chart is almost ready, only finishing touches are left.

<img src="https://github.com/user-attachments/assets/b42c7399-6a22-4730-b4f1-653c022a8c1c" />

Label for the DFA should actually cover multiple sectors. For that is recommended to draw custom callout lines:

1. <img width="304" height="726" alt="image" src="https://github.com/user-attachments/assets/34e07125-1706-4c2f-b0b9-1fd0069a3e2f" />
2. <img width="953" height="743" alt="image" src="https://github.com/user-attachments/assets/37d24db7-2bd6-4fca-92dc-ecd4f3febe13" />
3. <img width="531" height="423" alt="image" src="https://github.com/user-attachments/assets/f07ca27f-8e5d-49f1-9e34-522eaa599e81" />
4. <img width="526" height="798" alt="image" src="https://github.com/user-attachments/assets/b6872197-5311-42ed-add8-75ebf9d0457e" />
5. <img width="1060" height="835" alt="image" src="https://github.com/user-attachments/assets/b254ffd2-a782-41e6-9072-0c18ed67605a" />
6. <img width="861" height="781" alt="image" src="https://github.com/user-attachments/assets/3264cf71-3b31-44c9-8bd1-1850db9af74f" />

## Export

It's recommended to export the results in PNG or PDF. Unfortunately, SVG cannot handle custom fonts and it should be avoided. 300 DPI looks fine on most screens.

1. <img width="533" height="181" alt="image" src="https://github.com/user-attachments/assets/c45bfd64-1ede-49c3-8ac3-6b7379bcc331" />
2. <img width="567" height="556" alt="image" src="https://github.com/user-attachments/assets/a2131f7c-6840-49cc-84b3-002a149755d4" />

The result:

<img src="https://github.com/user-attachments/assets/f4fb49de-7271-47f6-8544-09d193f079ee" />
























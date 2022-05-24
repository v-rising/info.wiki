Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipsParentSystem/<>c
	static System.Void .cctor()
		ProjectM.UI.TooltipsParentSystem/<>c enumeratorInstance = new ProjectM.UI.TooltipsParentSystem/<>c()

		enumeratorInstance..ctor()
		ProjectM.UI.TooltipsParentSystem/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipsParentSystem/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipsParentSystem/<>c
	System.Void <OnUpdate>b__3_1(ProjectM.UI.TooltipEntry element, ProjectM.UI.TooltipEntry/Data data)

		UnityEngine.RectTransform rect = element.Rect
		ulong local5 = 0

		UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(rect) //(RectTransform layoutRoot)
		LocalizedText headerText = element.HeaderText

		headerText.Set(local5) //(LocalizationKey localizationKey)
		LocalizedText subHeaderText = element.SubHeaderText

		subHeaderText.Set(local5) //(LocalizationKey localizationKey)
		UnityEngine.UI.Image headerIcon = element.HeaderIcon

		headerIcon.sprite = local5
		LocalizedText descriptionText = element.DescriptionText

		descriptionText.Set(local5) //(LocalizationKey localizationKey)

		UnityEngine.RectTransform rect2 = element.Rect

		[instruction error - managed method being called is null]

		rect2.set_pivot()
		ulong local26 = 0

		UnityEngine.RectTransform rect3 = element.Rect
		  = data.

		[instruction error - managed method being called is null]
		  = rect3.

		rect3.position = local26
		return
		throw new System.NullReferenceException()



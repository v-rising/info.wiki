Type: MapRegionNameEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapRegionNameEntry
	System.Void SetData(UnityEngine.Vector3 anchoredPosition, StunLocalization.LocalizationKey textKey, System.Single alpha)
		LocalizedText text = this.Text

		text.Set()
		UnityEngine.CanvasGroup canvasGroup = this.CanvasGroup

		canvasGroup.alpha = alpha
		UnityEngine.RectTransform positionRect = this.PositionRect

		positionRect.set_anchoredPosition()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapRegionNameEntry
	System.Void .ctor()

		base..ctor()
		return



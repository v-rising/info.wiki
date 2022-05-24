Type: TooltipManagerComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipManagerComponent
	static System.Void SetTooltip(StunLocalization.LocalizationKey textKey, UnityEngine.Vector2 screenPosition, ProjectM.UI.PivotPresets pivot, System.Nullable`1<System.Single> maxWidth)
		System.Int32 local4 = pivot.value__
		ulong local5 = 0

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0

		..ctor(local8) //(T value)
		ProjectM.UI.TooltipManagerComponent.CurrentTooltipData = local5
		. = 
		. = 
		. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipManagerComponent
	static System.Void SetTooltip(System.String text, UnityEngine.Vector2 screenPosition, ProjectM.UI.PivotPresets pivot, System.Nullable`1<System.Single> maxWidth)
		System.Int32 local4 = pivot.value__
		ulong local5 = 0

		.ForceSet(text) //(String text)
		ulong local8 = 0
		ulong local9 = 0

		..ctor(local8) //(T value)
		ProjectM.UI.TooltipManagerComponent.CurrentTooltipData = local5
		. = 
		. = 
		. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipManagerComponent
	System.Void Update()
		UnityEngine.RectTransform tooltipRect = this.TooltipRect
		  = .

		UnityEngine.GameObject gameObject = tooltipRect.gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf != )
		    ulong local6 = 0

		    UnityEngine.GameObject gameObject2 = tooltipRect.gameObject

		    gameObject2.SetActive(local6) //(Boolean value)
		endif
        
		LocalizedText tooltipText = this.TooltipText

		T value = .Value
		  = .
		  = .
		  = .

		tooltipText.Set()
		UnityEngine.RectTransform tooltipRect2 = this.TooltipRect

		T value2 = .Value
		  = .

		ProjectM.UI.RectTransformExtensions.SetPivot()
		UnityEngine.RectTransform tooltipRect3 = this.TooltipRect

		T value3 = .Value
		ulong local18 = 0
		  = .

		tooltipRect3.set_position()
		ulong local21 = 0
		ProjectM.UI.TooltipManagerComponent.CurrentTooltipData = local21
		. = local21
		. = local21
		. = local21
		. = local21
		. = local21
		. = local21
		. = local21
		. = local21
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipManagerComponent
	System.Void .ctor()

		base..ctor()
		return



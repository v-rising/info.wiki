Type: ScreenEdgeIconEntry


	Generated Pseudocode:

	Declaring Type: ScreenEdgeIconEntry
	UnityEngine.RectTransform get_ParentRect()

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Transform parent = transform.parent

		    UnityEngine.RectTransform component = parent.GetComponent<UnityEngine.RectTransform>()
		    this._ParentRect = component
		    return component
		endif
        
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ScreenEdgeIconEntry
	System.Void Awake()
		ulong local1 = 0
		this._LS = local1
		this._LS.Values = local1
		this._LS._LocalizationGUID = local1
		this._LS._LocalizationGUID._c = local1
		this._LS.<IsModified>k__BackingField = local1
		return



	Generated Pseudocode:

	Declaring Type: ScreenEdgeIconEntry
	System.Void SetData(ScreenEdgeIconEntry/Data& data, ProjectM.ScreenEdgeIconDataComponent iconData, UnityEngine.Camera camera)
		ulong local4 = 0
		  = data.

		[instruction error - managed method being called is null]
		  = local4.

		UnityEngine.Vector3 vector3 = .WorldToScreenPoint()
		ulong local8 = 0
		System.Single single = vector3.z
		ulong local10 = 0

		if (local10 != 0)
		else
		endif
        
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(camera, local12) //(Object x, Object y)

		if (boolean == False)
            goto INSN_182751755
        endif

		UnityEngine.Transform transform = base.transform

		UnityEngine.Transform parent = transform.parent

		UnityEngine.RectTransform component = parent.GetComponent<UnityEngine.RectTransform>()
		this._ParentRect = component

		INSN_182751755:

		UnityEngine.Rect rect = .rect

		[instruction error - managed method being called is null]

		UnityEngine.Rect rect2 = .rect

		[instruction error - managed method being called is null]
		System.Single local27 =  * 0.5
		System.Single local29 =  * 0.5
		System.Single local30 =  / 2.75

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local33 = 0

		if (local33 > local30)
            goto INSN_1827518C6
        endif
		UnityEngine.UI.Image arrow = this.Arrow

		UnityEngine.GameObject gameObject = arrow.gameObject
		ulong local38 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local38) //(GameObject gameObject, Boolean isActive)

		if (iconData.HideDistanceWhenClose == False)
            goto INSN_182751AA0
        endif
		ulong local39 = 0

		INSN_1827518C6:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		UnityEngine.UI.Image arrow2 = this.Arrow

		UnityEngine.GameObject gameObject2 = arrow2.gameObject
		System.Boolean showArrow = iconData.ShowArrow

		StunShared.UI.UIHelper.SetActive(gameObject2, showArrow) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image arrow3 = this.Arrow

		UnityEngine.Transform transform2 = arrow3.transform
		ulong local53 = 0
		System.Single local54 = local53 * 57.29578

		transform2.set_eulerAngles()

		INSN_182751AA0:
		ulong local56 = 0

		UnityEngine.RectTransform rect3 = base.Rect

		rect3.anchoredPosition = local56
		System.Single distance = data.Distance
		ulong local61 = 0

		System.Boolean isNaN = System.Single.IsNaN(local61) //(Single f)

		if (isNaN != False)
            goto INSN_182751AE8
        endif

		if (distance > local8)
            goto INSN_182751AE8
        endif

		INSN_182751AE8:
		UnityEngine.CanvasGroup canvasGroup = this.CanvasGroup
		System.Single local65 = local63 / 10
		local54 = local65

		canvasGroup.alpha = local54
		UnityEngine.UI.Image icon = this.Icon
		UnityEngine.Sprite icon2 = iconData.Icon

		icon.sprite = icon2
		TMPro.TMP_Text text = this.Text

		if (local39 != 0)
            goto INSN_182751BBF
        endif

		UnityEngine.GameObject gameObject3 = text.gameObject
		ulong local74 = 0

		StunShared.UI.UIHelper.SetActive(gameObject3, local74) //(GameObject gameObject, Boolean isActive)
		return

		INSN_182751BBF:

		UnityEngine.GameObject gameObject4 = gameObject3.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject4, True) //(GameObject gameObject, Boolean isActive)
		StunLocalization.LocalizationKey lK_Distance = this.LK_Distance

		.SetSimple()
		StunLocalization.LocalizedKeyValue[] local80 = new StunLocalization.LocalizedKeyValue[1]

		if (Math == 1)
            goto INSN_182751CCC
        endif

		if (Math != 1)
            goto INSN_182751CBC
        endif

		if (Math == 1)
            goto INSN_182751CCC
        endif

		INSN_182751CBC:

		INSN_182751CCC:

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		local80[0] = constant106
		local80[0] = local87
		local80[0] = local88
		local80[0] = local89

		[instruction error - managed method being called is null]
		TMPro.TMP_Text text2 = this.Text

		text2.set_text()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ScreenEdgeIconEntry
	System.Void SetData_old(Unity.Mathematics.float3 worldPosition, System.Single scaleFactor, System.Boolean someBool)

		UnityEngine.Transform transform = base.transform
		ulong local6 = 0

		UnityEngine.Camera main = UnityEngine.Camera.main

		UnityEngine.Vector3 vector3 = local6.WorldToScreenPoint()
		ulong local11 = 0

		UnityEngine.RectTransform rect = base.Rect

		if (someBool == False)
		else
		endif
        

		rect.anchoredPosition = local11
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ScreenEdgeIconEntry
	UnityEngine.Vector3 WorldToScreenSpace(UnityEngine.Vector3 worldPos, UnityEngine.Camera camera, UnityEngine.RectTransform area)
		  = camera.

		UnityEngine.Vector3 vector3 = .WorldToScreenPoint()
		System.Single single = vector3.z

		System.Boolean boolean = UnityEngine.RectTransformUtility.ScreenPointToLocalPointInRectangle()

		if (boolean == False)
		    this. = local8
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ScreenEdgeIconEntry
	System.Void .ctor()

		base..ctor()
		return



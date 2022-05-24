Type: MapMarker


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Void OnEnable()
		this._Reset = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)
		ulong local2 = 0
		this._Hover = True

		System.Single time = UnityEngine.Time.time
		UnityEngine.UI.Image icon = this.Icon
		this._HoverStartTime = time
		  = this.
		  = this.

		icon.CrossFadeColor()
		TMPro.TMP_Text textElement1 = this.TextElement1
		UnityEngine.Color color = this._IconStates.Hover.Header.Color
		System.Single transitionTime = this._IconStates.Hover.Header.TransitionTime

		textElement1.CrossFadeColor(color, transitionTime, True, local11) //(Color targetColor, Single duration, Boolean ignoreTimeScale, Boolean useAlpha)
		TMPro.TMP_Text textElement2 = this.TextElement2
		UnityEngine.Color color2 = this._IconStates.Hover.SubHeader.Color
		System.Single transitionTime2 = this._IconStates.Hover.SubHeader.TransitionTime

		textElement2.CrossFadeColor(color2, transitionTime2, True, local16) //(Color targetColor, Single duration, Boolean ignoreTimeScale, Boolean useAlpha)
		System.Action`1<System.Boolean> _OnHover = this._OnHover

		if (_OnHover != 0)

		    _OnHover.Invoke(True) //(T obj)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		ulong local2 = 0
		this._Hover = False

		System.Single time = UnityEngine.Time.time
		UnityEngine.UI.Image icon = this.Icon
		this._HoverStopTime = time
		  = this.
		  = this.

		icon.CrossFadeColor()
		TMPro.TMP_Text textElement1 = this.TextElement1
		UnityEngine.Color color = this._IconStates.Normal.Header.Color
		System.Single transitionTime = this._IconStates.Normal.Header.TransitionTime

		textElement1.CrossFadeColor(color, transitionTime, True, local11) //(Color targetColor, Single duration, Boolean ignoreTimeScale, Boolean useAlpha)
		TMPro.TMP_Text textElement2 = this.TextElement2
		UnityEngine.Color color2 = this._IconStates.Normal.SubHeader.Color
		System.Single transitionTime2 = this._IconStates.Normal.SubHeader.TransitionTime

		textElement2.CrossFadeColor(color2, transitionTime2, True, local16) //(Color targetColor, Single duration, Boolean ignoreTimeScale, Boolean useAlpha)
		System.Action`1<System.Boolean> _OnHover = this._OnHover

		if (_OnHover != 0)
		    ulong local18 = 0

		    _OnHover.Invoke(local18) //(T obj)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)

		[instruction error - managed method being called is null]

		if (ExecuteEvents != 0)
		else

		    [instruction error - managed method being called is null]
		endif
        

		[instruction error - managed method being called is null]

		if (ExecuteEvents == 0)
            goto INSN_18106B21B
        endif

		INSN_18106B21B:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (ExecuteEvents == 0)
            goto INSN_18106B23E
        endif

		INSN_18106B23E:

		[instruction error - managed method being called is null]
		System.Action action = this._OnClick.Action

		if (action == 0)
            goto INSN_18106B2B4
        endif
		ProjectM.UI.MapIconClickAction _OnClick = this._OnClick

		if (eventData.<button>k__BackingField != _OnClick)
            goto INSN_18106B2B4
        endif
		ProjectM.UI.ModifierButtons modifiers = this._OnClick.Modifiers

		if (ExecuteEvents != modifiers)
            goto INSN_18106B2B4
        endif

		if (ExecuteEvents != )
            goto INSN_18106B2B4
        endif

		if (ExecuteEvents != )
            goto INSN_18106B2B4
        endif

		action.Invoke()
		return

		INSN_18106B2B4:

		UnityEngine.Transform transform = .transform

		UnityEngine.Transform parent = transform.parent

		UnityEngine.GameObject gameObject = parent.gameObject
		UnityEngine.EventSystems.ExecuteEvents/EventFunction`1<UnityEngine.EventSystems.IPointerClickHandler> s_PointerClickHandler = UnityEngine.EventSystems.ExecuteEvents.s_PointerClickHandler

		UnityEngine.GameObject gameObject2 = UnityEngine.EventSystems.ExecuteEvents.ExecuteHierarchy<UnityEngine.EventSystems.IPointerClickHandler>(gameObject, eventData, s_PointerClickHandler) //(GameObject root, BaseEventData eventData, EventFunction`1 callbackFunction)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Void TransitionToHover(System.Boolean instant)
		UnityEngine.UI.Image icon = this.Icon

		if (instant != False)
		else
		      = this.
		endif
        
		  = this.

		icon.CrossFadeColor()
		TMPro.TMP_Text textElement1 = this.TextElement1

		if (instant == False)
            goto INSN_18106CA06
        endif

		INSN_18106CA06:
		System.Single transitionTime = this._IconStates.Hover.Header.TransitionTime
		UnityEngine.Color color = this._IconStates.Hover.Header.Color

		textElement1.CrossFadeColor(color, transitionTime, True, local12) //(Color targetColor, Single duration, Boolean ignoreTimeScale, Boolean useAlpha)
		TMPro.TMP_Text textElement2 = this.TextElement2

		if (instant != False)
            goto INSN_18106CA5A
        endif

		INSN_18106CA5A:
		UnityEngine.Color color2 = this._IconStates.Hover.SubHeader.Color
		transitionTime = local14

		textElement2.CrossFadeColor(color2, transitionTime, True, local17) //(Color targetColor, Single duration, Boolean ignoreTimeScale, Boolean useAlpha)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Void TransitionToStandard(System.Boolean instant)
		UnityEngine.UI.Image icon = this.Icon

		if (instant != False)
		else
		      = this.
		endif
        
		  = this.

		icon.CrossFadeColor()
		TMPro.TMP_Text textElement1 = this.TextElement1

		if (instant == False)
            goto INSN_18106CB26
        endif

		INSN_18106CB26:
		System.Single transitionTime = this._IconStates.Normal.Header.TransitionTime
		UnityEngine.Color color = this._IconStates.Normal.Header.Color

		textElement1.CrossFadeColor(color, transitionTime, True, local12) //(Color targetColor, Single duration, Boolean ignoreTimeScale, Boolean useAlpha)
		TMPro.TMP_Text textElement2 = this.TextElement2

		if (instant != False)
            goto INSN_18106CB7A
        endif

		INSN_18106CB7A:
		UnityEngine.Color color2 = this._IconStates.Normal.SubHeader.Color
		transitionTime = local14

		textElement2.CrossFadeColor(color2, transitionTime, True, local17) //(Color targetColor, Single duration, Boolean ignoreTimeScale, Boolean useAlpha)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Void SetData(UnityEngine.Vector3 anchoredPosition, UnityEngine.Quaternion iconRotation, ProjectM.ManagedMapIconData managedMapIconData, ProjectM.MapIconData mapIconData, ProjectM.UI.LabelOverrides labelOverrides, System.Boolean showLabelIfExists, ProjectM.MapIconDrawMode mapIconDrawMode, System.Nullable`1<System.Single> alphaOverride, ProjectM.UI.MapIconClickAction onClick, System.Action`1<System.Boolean> onHover, System.Boolean isMinimap, System.Boolean showSiege, UnityEngine.Sprite overridedCastleIcon)
		ulong local14 = 0
		ulong local15 = 0
		this._OnClick = constant9
		this._OnHover = local15
		ulong local16 = 0

		this.SetIconData()

		if (this._Hover != local16)
		      = this.

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean != False)
		        ProjectM.MapIconOverrideState hover = this._IconStates.Hover
		          = this.
		          = this.
		    else
		        ProjectM.MapIconOverrideState normal = this._IconStates.Normal
		          = this.
		          = this.
		    endif
            

		    if (this._Reset != local16)
                goto INSN_18106BAE5
            endif
		    UnityEngine.Animator highlightAnimator = this.HighlightAnimator
		    ulong local24 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(highlightAnimator, local24) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_18106BAE5
            endif

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality()

		    if (boolean3 == False)
                goto INSN_18106BAE5
            endif
		    UnityEngine.UI.Image highlight = this.Highlight

		    UnityEngine.GameObject gameObject = highlight.gameObject

		    StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		    UnityEngine.Animator highlightAnimator2 = this.HighlightAnimator

		    highlightAnimator2.Play("MapHighlight") //(String stateName)

		    INSN_18106BAE5:
		    UnityEngine.UI.Image highlight2 = this.Highlight

		    UnityEngine.GameObject gameObject2 = highlight2.gameObject
		    ulong local39 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject2, local39) //(GameObject gameObject, Boolean isActive)
		    UnityEngine.UI.Image sieged = this.Sieged
		    ulong local42 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(sieged, local42) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_18106BB5F
            endif
		    UnityEngine.UI.Image sieged2 = this.Sieged
		    ulong local45 = 0

		    UnityEngine.GameObject gameObject3 = sieged2.gameObject

		    StunShared.UI.UIHelper.SetActive(gameObject3, local45) //(GameObject gameObject, Boolean isActive)

		    INSN_18106BB5F:

		    this.CheckReset()
		    UnityEngine.UI.Image icon = this.Icon

		    UnityEngine.RectTransform rectTransform = icon.rectTransform
		    UnityEngine.RectTransform positionRect = this.PositionRect
		    ulong local53 = 0

		    UnityEngine.Vector2 anchoredPosition = positionRect.anchoredPosition
		    System.Single single = anchoredPosition.z
		    UnityEngine.RectTransform positionRect2 = this.PositionRect

		    positionRect2.anchoredPosition = local53

		    UnityEngine.Quaternion rotation = .rotation

		    System.Boolean boolean5 = UnityEngine.Quaternion.op_Inequality()

		    if (boolean5 == False)
                goto INSN_18106BC91
            endif

		    rectTransform.set_rotation()

		    INSN_18106BC91:

		    System.Boolean boolean6 = UnityEngine.Object.op_Inequality()
		    UnityEngine.UI.Image icon2 = this.Icon

		    if (boolean6 != False)
                goto INSN_18106BCD2
            endif

		    INSN_18106BCD2:

		    icon2.set_sprite()
		    UnityEngine.UI.Image icon3 = this.Icon
		    UnityEngine.Sprite m_Sprite = icon3.m_Sprite
		    ulong local74 = 0

		    System.Boolean boolean7 = UnityEngine.Object.op_Inequality(m_Sprite, local74) //(Object x, Object y)
		    UnityEngine.UI.Image icon4 = this.Icon

		    UnityEngine.GameObject gameObject4 = icon4.gameObject

		    System.Boolean activeSelf = gameObject4.activeSelf
		    UnityEngine.UI.Image icon5 = this.Icon

		    UnityEngine.GameObject gameObject5 = icon5.gameObject

		    StunShared.UI.UIHelper.SetActive(gameObject5, boolean7) //(GameObject gameObject, Boolean isActive)

		    if (boolean7 == False)
                goto INSN_18106BE6F
            endif
		    UnityEngine.UI.Image icon6 = this.Icon

		    StunShared.UI.UIHelper.SetNativeSize(icon6) //(Image image)

		    UnityEngine.RectTransform rectTransform2 = icon6.rectTransform

		    UnityEngine.Vector2 sizeDelta = rectTransform2.sizeDelta
		    UnityEngine.UI.Image icon7 = this.Icon
		    ulong local92 = 0

		    UnityEngine.RectTransform rectTransform3 = icon7.rectTransform

		    rectTransform3.sizeDelta = local92
		    UnityEngine.UI.Image icon8 = this.Icon

		    UnityEngine.RectTransform rectTransform4 = icon8.rectTransform

		    UnityEngine.Rect rect = .rect

		    UnityEngine.Vector2 size = .size

		    INSN_18106BE6F:
		    UnityEngine.CanvasGroup canvasGroup = this.CanvasGroup

		    System.Single value = .Value

		    canvasGroup.alpha = 1
		      = canvasGroup.
		    System.IntPtr m_CachedPtr = canvasGroup.m_CachedPtr
		    canvasGroup. = constant82
		      = canvasGroup.
		    canvasGroup.m_CachedPtr = m_CachedPtr
		      = canvasGroup.
		    canvasGroup. = constant82
		      = canvasGroup.
		    canvasGroup. = m_CachedPtr
		      = canvasGroup.
		    canvasGroup. = constant82
		      = canvasGroup.
		    canvasGroup. = m_CachedPtr
		      = canvasGroup.
		    canvasGroup. = constant82
		      = canvasGroup.
		    canvasGroup. = constant82
		      = canvasGroup.
		    canvasGroup. = m_CachedPtr
		    canvasGroup. = constant82
		    canvasGroup. = size

		    if (this._Hover == local16)
                goto INSN_18106BF33
            endif

		    INSN_18106BF33:
		    System.Boolean showOnBigMap = this._IconStates.Normal.Header.ShowOnBigMap

		    if (iconRotation != showOnBigMap)
                goto INSN_18106BF5C
            endif

		    INSN_18106BF5C:

		    System.Boolean isEmpty = canvasGroup.IsEmpty

		    if (isEmpty == False)
                goto INSN_18106BF92
            endif

		    System.Boolean isEmpty2 = canvasGroup.IsEmpty

		    if (isEmpty2 == False)
                goto INSN_18106BF92
            endif

		    [instruction error - managed method being called is null]
		    System.Boolean local114 = isEmpty2 == False

		    INSN_18106BF92:
		    TMPro.TMP_Text textElement1 = this.TextElement1

		    UnityEngine.GameObject gameObject6 = textElement1.gameObject

		    StunShared.UI.UIHelper.SetActive(gameObject6, True) //(GameObject gameObject, Boolean isActive)

		    if (True == 0)
                goto INSN_18106C163
            endif
		    UnityEngine.UI.Image icon9 = this.Icon
		    UnityEngine.Sprite m_Sprite2 = icon9.m_Sprite
		    UnityEngine.Sprite sprite_CastleDecay = this.Sprite_CastleDecay

		    System.Boolean boolean8 = UnityEngine.Object.op_Equality(m_Sprite2, sprite_CastleDecay) //(Object x, Object y)

		    if (boolean8 != False)
                goto INSN_18106C0F9
            endif

		    [instruction error - managed method being called is null]

		    if (boolean8 == False)
                goto INSN_18106C03F
            endif
		    LocalizedText label1 = this.Label1

		    INSN_18106C03F:
		    TMPro.TMP_Text textElement12 = this.TextElement1

		    System.String text = textElement12.text
		    System.Boolean local128 = text == 0

		    if (text == 0)
                goto INSN_18106C0CB
            endif
		    TMPro.TMP_Text textElement13 = this.TextElement1

		    System.String text2 = textElement13.text

		    Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString64.

		    System.Boolean boolean9 = Unity.Collections.FixedString64.op_Inequality()

		    INSN_18106C0CB:

		    if (boolean9 == False)
                goto INSN_18106C11F
            endif
		    LocalizedText label12 = this.Label1

		    System.String string = canvasGroup.ToString()

		    label12.ForceSet(string) //(String text)

		    INSN_18106C0F9:
		    LocalizedText label13 = this.Label1
		    StunLocalization.LocalizationKey lKey_DecayedCastle = this.LKey_DecayedCastle

		    label13.Set(lKey_DecayedCastle) //(LocalizationKey localizationKey)

		    INSN_18106C11F:
		    LocalizedText label14 = this.Label1

		    UnityEngine.RectTransform rect2 = label14.Rect

		    UnityEngine.Rect rect3 = .rect

		    UnityEngine.Vector2 size2 = .size

		    INSN_18106C163:
		      = canvasGroup.
		      = canvasGroup.
		      = canvasGroup.
		      = canvasGroup.
		      = canvasGroup.
		      = canvasGroup.
		      = canvasGroup.
		      = canvasGroup.
		      = canvasGroup.

		    if (this._Hover == local16)
                goto INSN_18106C1DF
            endif

		    INSN_18106C1DF:
		    System.Boolean showOnBigMap2 = this._IconStates.Normal.SubHeader.ShowOnBigMap

		    if (iconRotation == showOnBigMap2)
                goto INSN_18106C21F
            endif

		    System.Boolean isEmpty3 = .IsEmpty

		    if (isEmpty3 != False)
                goto INSN_18106C20B
            endif

		    INSN_18106C20B:

		    System.Boolean isEmpty4 = .IsEmpty
		    System.Boolean local159 = isEmpty4 == False

		    INSN_18106C21F:
		    TMPro.TMP_Text textElement2 = this.TextElement2

		    UnityEngine.GameObject gameObject7 = textElement2.gameObject

		    StunShared.UI.UIHelper.SetActive(gameObject7, local159) //(GameObject gameObject, Boolean isActive)

		    if (local159 == False)
                goto INSN_18106C356
            endif
		    ulong local164 = 0

		    System.Boolean isEmpty5 = gameObject7.IsEmpty
		    LocalizedText label2 = this.Label2

		    if (isEmpty5 == False)
                goto INSN_18106C289
            endif
		      = isEmpty5.

		    INSN_18106C289:
		      = canvasGroup.
		    System.IntPtr m_CachedPtr2 = canvasGroup.m_CachedPtr
		    local164.m_value = constant127
		      = canvasGroup.
		    local164. = m_CachedPtr2
		      = canvasGroup.
		    local164. = constant127
		      = canvasGroup.
		    local164. = m_CachedPtr2
		      = canvasGroup.
		    local164. = constant127
		      = canvasGroup.
		    local164. = m_CachedPtr2
		      = canvasGroup.
		    local164. = constant127
		      = canvasGroup.
		    local164. = m_CachedPtr2
		      = canvasGroup.
		    local164. = constant127
		    local164. = m_CachedPtr2
		    local164. = isEmpty5

		    label2.Set()
		    LocalizedText label15 = this.Label1

		    UnityEngine.RectTransform rect4 = label15.Rect

		    UnityEngine.Rect rect5 = .rect

		    UnityEngine.Vector2 size3 = .size

		    INSN_18106C356:
		    UnityEngine.UI.Image icon10 = this.Icon

		    UnityEngine.GameObject gameObject8 = icon10.gameObject

		    System.Boolean activeSelf2 = gameObject8.activeSelf

		    if (activeSelf2 == False)
                goto INSN_18106C3E0
            endif
		    ulong local184 = 0

		    UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		    local184.anchoredPosition = zero

		    UnityEngine.Rect rect6 = .rect

		    UnityEngine.Vector2 size4 = .size

		    INSN_18106C3E0:
		    LocalizedText label22 = this.Label2

		    UnityEngine.GameObject gameObject9 = label22.gameObject

		    System.Boolean activeSelf3 = gameObject9.activeSelf

		    if (activeSelf3 == False)
                goto INSN_18106C4BB
            endif
		    LocalizedText label23 = this.Label2

		    UnityEngine.RectTransform rect7 = label23.Rect

		    UnityEngine.Rect rect8 = .rect

		    UnityEngine.Vector2 size5 = .size
		    LocalizedText label24 = this.Label2
		    ulong local206 = 0

		    UnityEngine.RectTransform rect9 = label24.Rect

		    rect9.anchoredPosition = local206

		    INSN_18106C4BB:
		    LocalizedText label16 = this.Label1

		    UnityEngine.GameObject gameObject10 = label16.gameObject

		    System.Boolean activeSelf4 = gameObject10.activeSelf

		    if (activeSelf4 == False)
                goto INSN_18106C584
            endif
		    LocalizedText label17 = this.Label1

		    UnityEngine.RectTransform rect10 = label17.Rect

		    UnityEngine.Rect rect11 = .rect

		    UnityEngine.Vector2 size6 = .size
		    LocalizedText label18 = this.Label1
		    ulong local223 = 0

		    UnityEngine.RectTransform rect12 = label18.Rect

		    rect12.anchoredPosition = local223

		    INSN_18106C584:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Void SetData(UnityEngine.Vector3 anchoredPosition, Unity.Transforms.Rotation rotationInWorld, ProjectM.ManagedMapIconData managedMapIconData, ProjectM.MapIconData mapIconData, ProjectM.UI.LabelOverrides labelOverrides, System.Boolean showLabelIfExists, ProjectM.MapIconDrawMode mapIconDrawMode, System.Nullable`1<System.Single> alphaOverride, ProjectM.UI.MapIconClickAction onClickAction, System.Boolean isMinimap, System.Boolean showSiege, UnityEngine.Sprite overridedCastleIcon)

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		if (managedMapIconData.ShowObjectRotation != False)

		    [instruction error - managed method being called is null]

		    UnityEngine.Vector3 eulerAngles = .eulerAngles

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()
		endif
        
		  = identity.
		  = identity.
		  = identity.
		  = identity.
		  = identity.
		  = identity.
		  = identity.
		  = identity.
		  = identity.
		  = identity.
		  = identity.
		  = identity.
		System.Single single = anchoredPosition.z

		this.SetData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Void SetIconData(ProjectM.ManagedMapIconData mapIconData, ProjectM.MapIconDrawMode iconDrawMode, UnityEngine.Sprite overridedCastleIcon)
		ProjectM.ManagedMapIconData _IconData = this._IconData
		System.Int32 local5 = iconDrawMode.value__

		if (_IconData != 0)
		    ProjectM.PrefabGUID prefabGUID = _IconData.PrefabGUID

		    [instruction error - managed method being called is null]

		    if (_IconData == 0)

		        if (this._DrawMode != local5)
		        endif
                
		        this._Reset = True
		    endif
            
		    this._DrawMode = local5
		    this._IconData = mapIconData
		    ProjectM.ManagedMapIconData _IconData2 = this._IconData
		    ulong local12 = 0

		    System.Boolean boolean = this.TryGetIconState()

		    if (boolean != False)
                goto INSN_18106C875
            endif
		    ProjectM.MapIconState normalState = _IconData2.NormalState
		      = _IconData2.
		      = _IconData2.
		    System.Single single = _IconData2.NormalState.Header.Color.g
		    ProjectM.MapIconLabelSettings subHeader = _IconData2.NormalState.SubHeader

		    ProjectM.MapIconOverrideState mapIconOverrideState = this.MakeMapIconOverrideState()
		      = mapIconOverrideState.
		      = mapIconOverrideState.
		      = mapIconOverrideState.
		    System.Boolean overrideTransitionTime = mapIconOverrideState.Header.OverrideTransitionTime
		    ProjectM.MapIconState hoverState = _IconData2.HoverState
		      = _IconData2.
		      = _IconData2.
		    System.Single single2 = _IconData2.HoverState.Header.Color.g
		    ProjectM.MapIconLabelSettings subHeader2 = _IconData2.HoverState.SubHeader

		    ProjectM.MapIconOverrideState mapIconOverrideState2 = this.MakeMapIconOverrideState()
		      = mapIconOverrideState2.
		      = mapIconOverrideState2.
		      = mapIconOverrideState2.
		    System.IntPtr m_CachedPtr = this.m_CachedPtr
		    mapIconOverrideState2. = constant12
		    mapIconOverrideState2. = m_CachedPtr
		    mapIconOverrideState2. = constant12
		    mapIconOverrideState2. = m_CachedPtr
		    mapIconOverrideState2. = constant12
		    mapIconOverrideState2. = m_CachedPtr
		    mapIconOverrideState2. = constant12
		    mapIconOverrideState2. = m_CachedPtr

		    if (_IconData2 != 0)
                goto INSN_18106C820
            endif

		    INSN_18106C875:
		    mapIconOverrideState2. = constant12
		    mapIconOverrideState2. = m_CachedPtr
		    mapIconOverrideState2. = constant12
		    mapIconOverrideState2. = m_CachedPtr
		    mapIconOverrideState2. = constant12
		    mapIconOverrideState2. = m_CachedPtr
		    mapIconOverrideState2. = constant12
		    mapIconOverrideState2. = m_CachedPtr

		    if (_IconData2 != 0)
                goto INSN_18106C890
            endif
		      = mapIconOverrideState2.
		    this._IconStates = constant15
		      = mapIconOverrideState2.
		    this._IconStates = m_CachedPtr
		      = mapIconOverrideState2.
		    this._IconStates = constant15
		      = mapIconOverrideState2.
		    this._IconStates = m_CachedPtr
		      = mapIconOverrideState2.
		    this._IconStates = constant15
		      = mapIconOverrideState2.
		    this._IconStates = m_CachedPtr
		      = mapIconOverrideState2.
		    this._IconStates = constant15
		    this._IconStates = m_CachedPtr

		    if (_IconData2 != 0)
                goto INSN_18106C900
            endif
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Void CheckReset()

		if (this._Reset != False)
		    UnityEngine.EventSystems.PointerEventData _PointerData = this._PointerData

		    UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		    _PointerData.<position>k__BackingField = 0
		    _PointerData.<position>k__BackingField.y = 0
		    System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> results = this.results

		    results.Clear()
		    ulong local5 = 0

		    UnityEngine.EventSystems.EventSystem current = UnityEngine.EventSystems.EventSystem.current
		    System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> results2 = this.results
		    UnityEngine.EventSystems.PointerEventData _PointerData2 = this._PointerData

		    current.RaycastAll(_PointerData2, results2) //(PointerEventData eventData, List`1 raycastResults)
		    System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> results3 = this.results

		    if ( > 0)
		        ulong local11 = 0

		        if (local11 < )
		            ulong local12 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = results3._items
		            T t = _items[local11]

		            System.Boolean boolean = UnityEngine.Object.op_Equality()

		            if (boolean == False)
		                System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> results4 = this.results
		                local11 += 1
		                local11 += 72
		            endwhile
                    
		            goto INSN_181069FED
                    
		            System.Int64 local19 = 1

		            this.TransitionToHover(local19) //(Boolean instant)
		            this._Reset = False
		        else
		            System.Int64 local21 = 1

		            this.TransitionToStandard(local21) //(Boolean instant)
		            this._Reset = False
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Boolean IsHovered()
		UnityEngine.EventSystems.PointerEventData _PointerData = this._PointerData
		ulong local2 = 0

		UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		_PointerData.<position>k__BackingField = 0
		_PointerData.<position>k__BackingField.y = 0
		System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> results = this.results

		results.Clear()
		ulong local6 = 0

		UnityEngine.EventSystems.EventSystem current = UnityEngine.EventSystems.EventSystem.current
		System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> results2 = this.results
		UnityEngine.EventSystems.PointerEventData _PointerData2 = this._PointerData

		current.RaycastAll(_PointerData2, results2) //(PointerEventData eventData, List`1 raycastResults)
		System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> results3 = this.results

		if ( > 0)
		    ulong local12 = 0

		    while (local12 < )
		        ulong local13 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = results3._items
		        T t = _items[local12]

		        System.Boolean boolean = UnityEngine.Object.op_Equality()

		        if (boolean == False)
		            System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> results4 = this.results
		            local12 += 1
		            local12 += 72
		        endwhile
                
		        goto INSN_18106A4DC
                
		    endif
            
		    return local2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	ProjectM.MapIconStates GetIconStatesDataFrom(ProjectM.MapIconDrawMode iconDrawMode, ProjectM.ManagedMapIconData iconData, UnityEngine.Sprite overridedCastleIcon)

		System.Boolean boolean = iconDrawMode.TryGetIconState()

		if (boolean == False)
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.

		    ProjectM.MapIconOverrideState mapIconOverrideState = iconDrawMode.MakeMapIconOverrideState()
		      = mapIconOverrideState.
		      = mapIconOverrideState.
		      = mapIconOverrideState.
		    System.Boolean overrideTransitionTime = mapIconOverrideState.Header.OverrideTransitionTime
		    UnityEngine.Color color = mapIconOverrideState.SubHeader.Color
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.

		    ProjectM.MapIconOverrideState mapIconOverrideState2 = iconDrawMode.MakeMapIconOverrideState()
		      = mapIconOverrideState2.
		      = mapIconOverrideState2.
		      = mapIconOverrideState2.
		    System.Boolean overrideTransitionTime2 = mapIconOverrideState2.Header.OverrideTransitionTime
		      = iconDrawMode.
		    this.Color_CastleDecay = constant9
		      = iconDrawMode.
		    this.Color_CastleDecay = overrideTransitionTime2
		      = iconDrawMode.
		    this.Color_CastleDecay = constant9
		      = iconDrawMode.
		    this.Color_CastleDecay = overrideTransitionTime2
		      = iconDrawMode.
		    this.Color_CastleDecay = constant9
		      = iconDrawMode.
		    this.Color_CastleDecay = overrideTransitionTime2
		      = iconDrawMode.
		    this.Color_CastleDecay = constant9
		    this.Color_CastleDecay = overrideTransitionTime2

		    if (overridedCastleIcon == 0)
		    else
		          = boolean.
		        this.Color_CastleDecay = constant11
		          = boolean.
		        this.Color_CastleDecay = 
		          = boolean.
		        this.Color_CastleDecay = constant11
		          = boolean.
		        this.Color_CastleDecay = 
		          = boolean.
		        this.Color_CastleDecay = constant11
		          = boolean.
		        this.Color_CastleDecay = 
		          = boolean.
		        this.Color_CastleDecay = constant11
		        this.Color_CastleDecay = 

		        if (overridedCastleIcon == 0)
		        endif
                
		        return this
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	ProjectM.MapIconOverrideState MakeMapIconOverrideState(ProjectM.MapIconState state, UnityEngine.Sprite overridedCastleIcon)
		System.IntPtr m_CachedPtr = overridedCastleIcon.m_CachedPtr
		ulong local4 = 0
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)
		      = state.

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 != False)
		          = state.
		    else
		        System.IntPtr m_CachedPtr2 = overridedCastleIcon.m_CachedPtr
		          = overridedCastleIcon.
		          = overridedCastleIcon.
		          = overridedCastleIcon.
		    endif
            
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		    System.IntPtr m_CachedPtr3 = overridedCastleIcon.m_CachedPtr
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		    ulong local19 = 0
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		    ulong local23 = 0
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		    this. = local25
		    this.m_CachedPtr = m_CachedPtr3
		    this._Rect = local25
		    this.CanvasGroup = m_CachedPtr3
		    this.LayoutGroup = local25
		    this.Highlight = m_CachedPtr3
		    this.PlayerSprite = local25
		    return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	ProjectM.MapIconOverrideState MakeMapIconOverrideState(ProjectM.MapIconState state, ProjectM.MapIconOverrideState stateOverride, UnityEngine.Sprite overridedCastleIcon)
		System.IntPtr m_CachedPtr = overridedCastleIcon.m_CachedPtr
		ulong local5 = 0
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		if (constant5 != local5)
		    System.IntPtr m_CachedPtr2 = overridedCastleIcon.m_CachedPtr
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		      = overridedCastleIcon.
		else
		      = stateOverride.
		      = stateOverride.
		      = stateOverride.
		    UnityEngine.Color color = stateOverride.Header.Color
		endif
        

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean == False)
            goto INSN_18106AAED
        endif
		  = state.

		System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		if (boolean2 == False)
            goto INSN_18106AAED
        endif
		  = state.

		INSN_18106AAED:
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		if ( == 0)
            goto INSN_18106AB67
        endif
		System.IntPtr m_CachedPtr3 = overridedCastleIcon.m_CachedPtr
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		INSN_18106AB67:
		  = stateOverride.
		  = stateOverride.
		  = stateOverride.
		UnityEngine.Color color2 = stateOverride.Header.Color
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		if (boolean2 == False)
            goto INSN_18106AC10
        endif
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		INSN_18106AC10:
		  = stateOverride.
		  = stateOverride.
		  = stateOverride.
		UnityEngine.Color color3 = stateOverride.Header.Color
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		if (boolean2 != False)
            goto INSN_18106AC7D
        endif
		ulong local28 = 0

		INSN_18106AC7D:
		  = stateOverride.
		  = stateOverride.
		  = stateOverride.
		UnityEngine.Color color4 = stateOverride.Header.Color
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		System.Boolean local30 = local28 != 0
		  = overridedCastleIcon.

		if (local28 == 0)
            goto INSN_18106AD25
        endif
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		INSN_18106AD25:
		  = stateOverride.
		  = stateOverride.
		UnityEngine.Color color5 = stateOverride.Header.Color
		  = overridedCastleIcon.
		ulong local33 = 0
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		if (local33 == 0)
            goto INSN_18106AE05
        endif
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		INSN_18106AE05:
		  = stateOverride.
		  = stateOverride.
		UnityEngine.Color color6 = stateOverride.Header.Color
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		if (local33 == 0)
            goto INSN_18106AEAA
        endif
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		INSN_18106AEAA:
		  = stateOverride.
		  = stateOverride.
		UnityEngine.Color color7 = stateOverride.Header.Color
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		if (local33 == 0)
            goto INSN_18106AF31
        endif
		  = overridedCastleIcon.

		INSN_18106AF31:
		  = stateOverride.
		  = stateOverride.
		UnityEngine.Color color8 = stateOverride.Header.Color
		  = overridedCastleIcon.

		if ( == 0)
            goto INSN_18106AF8C
        endif
		  = overridedCastleIcon.

		INSN_18106AF8C:
		  = stateOverride.
		UnityEngine.Color color9 = stateOverride.Header.Color
		ulong local38 = 0
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		if (local38 == 0)
            goto INSN_18106B020
        endif
		  = overridedCastleIcon.

		INSN_18106B020:
		UnityEngine.Color color10 = stateOverride.Header.Color
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		if (color10 == 0)
            goto INSN_18106B07C
        endif
		  = overridedCastleIcon.

		INSN_18106B07C:
		UnityEngine.Color color11 = stateOverride.Header.Color
		  = overridedCastleIcon.
		  = overridedCastleIcon.

		if (color11 == 0)
            goto INSN_18106B0CD
        endif
		  = overridedCastleIcon.

		INSN_18106B0CD:
		UnityEngine.Color color12 = stateOverride.Header.Color
		this. = color12
		this.m_CachedPtr = 0
		this._Rect = color12
		this.CanvasGroup = 0
		this.LayoutGroup = color12
		this.Highlight = 0
		this.PlayerSprite = color12
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Boolean TryGetIconState(ProjectM.MapIconDrawMode iconDrawMode, ProjectM.ManagedMapIconData iconData, UnityEngine.Sprite overridedCastleIcon, ProjectM.MapIconStates& mapIconStates)
		System.Int32 local5 = iconDrawMode.value__
		ProjectM.MapIconStates[] visualOverrides = iconData.VisualOverrides
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 length = visualOverrides.Length
		System.Int32 2 = 2

		while (local10 < length)
		    local10 = local9
		    local9 += 32
		    local9 += visualOverrides
		    System.Int32 128 = 128
		      = local9.
		    System.Int32 128 = 128

		    if (local9 == length)
		          = local9.
		        System.Int32 128 = 128

		        if (local9 != length)
                    goto INSN_18106CCC0
                endif
		        local9 += 1
		        local10 = local9
		    endwhile
            
		    goto INSN_18106CF9A
            
		    ProjectM.MapIconState normalState = iconData.NormalState
		      = iconData.
		      = iconData.
		    System.Single single = iconData.NormalState.Header.Color.g
		    ProjectM.MapIconLabelSettings subHeader = iconData.NormalState.SubHeader

		    ProjectM.MapIconOverrideState mapIconOverrideState = .MakeMapIconOverrideState()
		      = mapIconOverrideState.
		      = mapIconOverrideState.
		      = mapIconOverrideState.
		    System.Boolean overrideTransitionTime = mapIconOverrideState.Header.OverrideTransitionTime
		    ProjectM.MapIconState hoverState = iconData.HoverState
		      = iconData.
		      = iconData.
		    System.Single single2 = iconData.HoverState.Header.Color.g
		    ProjectM.MapIconLabelSettings subHeader2 = iconData.HoverState.SubHeader

		    ProjectM.MapIconOverrideState mapIconOverrideState2 = .MakeMapIconOverrideState()
		      = mapIconOverrideState2.
		    ulong local28 = 0
		      = mapIconOverrideState2.
		      = mapIconOverrideState2.
		      = local28.
		    System.Int32 128 = 128
		    System.Int64 local33 = 1
		    return local33

		    INSN_18106CF9A:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMarker
	System.Void .ctor()
		ulong local1 = 0

		UnityEngine.EventSystems.EventSystem current = UnityEngine.EventSystems.EventSystem.current
		UnityEngine.EventSystems.PointerEventData pointerEventData = new UnityEngine.EventSystems.PointerEventData()

		pointerEventData..ctor(current) //(EventSystem eventSystem)
		pointerEventData.<pointerId>k__BackingField = 4294967295
		this._PointerData = pointerEventData
		System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult> list = new System.Collections.Generic.List`1<UnityEngine.EventSystems.RaycastResult>()

		list..ctor()
		this.results = list

		base..ctor()
		return
		throw new System.NullReferenceException()



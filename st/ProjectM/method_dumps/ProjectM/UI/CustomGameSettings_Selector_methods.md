Type: CustomGameSettings_Selector


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Selector
	System.Void Awake()

		this.InitIndicatorCache()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Selector
	System.Void InitIndicatorCache()

		if (this._IndexIndicatorCache == 0)
		    StunShared.UI.UI_Cache`1<ProjectM.UI.SelectorIndexIndicator> uI_Cache = new StunShared.UI.UI_Cache`1<ProjectM.UI.SelectorIndexIndicator>()

		    uI_Cache..ctor()
		    this._IndexIndicatorCache = uI_Cache
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Selector
	System.Void Initialize(StunLocalization.LocalizationKey textKey, System.Nullable`1<StunLocalization.LocalizationKey> tooltipKey, System.Int32 defValue, System.Int32 initValue, System.Collections.Generic.List`1<System.String> keys, System.Boolean loopAround, System.Boolean useIndexIndicator, System.Action`2<System.Int32,System.Int32> onValueChange)
		ulong local9 = 0
		ProjectM.UI.CustomGameSettings_Selector/<>c__DisplayClass17_0 enumeratorInstance = new ProjectM.UI.CustomGameSettings_Selector/<>c__DisplayClass17_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.defValue = defValue
		this._Keys = 0
		this._LoopAround = 0
		this._UseIndexIndicator = 0
		this._CurrentIndex = 0

		this.InitIndicatorCache()
		LocalizedText headerText = this.HeaderText

		headerText.Set()

		this.SetValue()
		ProjectM.UI.SimpleStunButton selectorPrevButton = this.SelectorPrevButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = selectorPrevButton.m_OnClick

		m_OnClick.RemoveAllListeners()
		ProjectM.UI.SimpleStunButton selectorPrevButton2 = this.SelectorPrevButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = selectorPrevButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'LeftButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton selectorNextButton = this.SelectorNextButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = selectorNextButton.m_OnClick

		m_OnClick3.RemoveAllListeners()
		ProjectM.UI.SimpleStunButton selectorNextButton2 = this.SelectorNextButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = selectorNextButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'RightButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction2) //(UnityAction call)

		if ( != 0)

		    T value = .Value

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)
		        ProjectM.UI.SimpleStunButton infoButton = this.InfoButton

		        T value2 = .Value
		        infoButton.m_NormalTooltipText = constant42
		    endif
            
		    ProjectM.UI.SimpleStunButton infoButton2 = this.InfoButton

		    UnityEngine.Transform transform = infoButton2.transform

		    if ( != 0)
                goto INSN_184B81EBC
            endif

		    INSN_184B81EBC:

		    T value3 = .Value

		    System.Boolean isEmpty2 = .IsEmpty
		    System.Boolean local48 = isEmpty2 == False

		    StunShared.UI.UIHelper.SetActive(transform, local48) //(Transform transform, Boolean isActive)
		    ProjectM.UI.SimpleStunButton resetButton = this.ResetButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = resetButton.m_OnClick

		    m_OnClick5.RemoveAllListeners()
		    ProjectM.UI.SimpleStunButton resetButton2 = this.ResetButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick6 = resetButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		    unityAction3..ctor(enumeratorInstance, {'<Initialize>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick6.AddListener(unityAction3) //(UnityAction call)
		    this._OnValueChange = 0
		    UnityEngine.UI.Image modified = this.Modified
		    System.Int32 defValue = enumeratorInstance.defValue

		    UnityEngine.GameObject gameObject = modified.gameObject
		    ulong local63 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local63) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.SimpleStunButton resetButton3 = this.ResetButton
		    System.Boolean local65 = defValue != constant16

		    resetButton3.interactable = local65
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Selector
	System.Void SetModified(System.Boolean modified, System.Boolean initDiff)
		UnityEngine.UI.Image modified = this.Modified

		UnityEngine.GameObject gameObject = modified.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, initDiff) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton resetButton = this.ResetButton
		initDiff = modified

		resetButton.interactable = initDiff
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Selector
	System.Void LeftButton_OnClick()
		System.Int32 -1 = 4294967295

		this.TryChangeIndex(-1) //(Int32 indexAdd)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Selector
	System.Void RightButton_OnClick()
		System.Int32 1 = 1

		this.TryChangeIndex(1) //(Int32 indexAdd)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Selector
	System.Void TryChangeIndex(System.Int32 indexAdd)
		System.Int32 _CurrentIndex = this._CurrentIndex
		System.Collections.Generic.List`1<System.String> _Keys = this._Keys
		_CurrentIndex += indexAdd

		if (this._LoopAround == False)
		    System.Int32 _size = _Keys._size
		    ulong local6 = 0

		    System.Int32 int32 = UnityEngine.Mathf.Clamp(_CurrentIndex, local6, _size) //(Int32 value, Int32 min, Int32 max)
		else
		    System.Int32 _size2 = _Keys._size
		endif
        

		this.SetValue(_size2) //(Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Selector
	System.Void SetValue(System.Int32 index)
		System.Collections.Generic.List`1<System.String> _Keys = this._Keys
		System.Int32 _CurrentIndex = this._CurrentIndex
		System.Int32 _size = _Keys._size
		ulong local6 = 0

		System.Int32 int32 = UnityEngine.Mathf.Clamp(index, local6, _size) //(Int32 value, Int32 min, Int32 max)
		System.Collections.Generic.List`1<System.String> _Keys2 = this._Keys
		LocalizedText selectorText = this.SelectorText
		this._CurrentIndex = int32
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _Keys2._items
		T t = _items[index]

		selectorText.ForceSet()
		ProjectM.UI.SimpleStunButton selectorPrevButton = this.SelectorPrevButton
		ulong local15 = 0
		System.Int32 1 = 1

		if (this._LoopAround != local15)
		else
		    System.Boolean local16 = this._CurrentIndex > local15
		endif
        

		selectorPrevButton.interactable = local16
		ProjectM.UI.SimpleStunButton selectorNextButton = this.SelectorNextButton

		if (this._LoopAround != local15)
            goto INSN_184B8218E
        endif
		System.Collections.Generic.List`1<System.String> _Keys3 = this._Keys
		System.Int32 _CurrentIndex2 = this._CurrentIndex
		_CurrentIndex2 += 1
		System.Boolean local21 = _CurrentIndex2 < 

		INSN_184B8218E:

		selectorNextButton.interactable = local21
		System.Boolean _UseIndexIndicator = this._UseIndexIndicator
		UnityEngine.RectTransform indexIndicatorNode = this.IndexIndicatorNode

		StunShared.UI.UIHelper.SetActive(indexIndicatorNode, _UseIndexIndicator) //(RectTransform transform, Boolean isActive)

		if (this._UseIndexIndicator == local15)
            goto INSN_184B8228E
        endif
		StunShared.UI.UI_Cache`1<ProjectM.UI.SelectorIndexIndicator> _IndexIndicatorCache = this._IndexIndicatorCache

		_IndexIndicatorCache.StartUpdate()
		System.Collections.Generic.List`1<System.String> _Keys4 = this._Keys
		StunShared.UI.UI_Cache`1<ProjectM.UI.SelectorIndexIndicator> _IndexIndicatorCache2 = this._IndexIndicatorCache

		if (local15 >= )
            goto INSN_184B8227D
        endif
		ulong local29 = 0

		System.Boolean element = _IndexIndicatorCache2.GetElement(local15, local29) //(T& element, Int32 index)
		System.Boolean local31 = local15 == this._CurrentIndex

		local15.SetSelected(local31) //(Boolean selected)
		System.Collections.Generic.List`1<System.String> _Keys5 = this._Keys
		local15 += 1

		INSN_184B8227D:

		local15.EndUpdate()

		INSN_184B8228E:
		System.Int32 _CurrentIndex3 = this._CurrentIndex

		if (_CurrentIndex == _CurrentIndex3)
            goto INSN_184B822AF
        endif
		System.Action`2<System.Int32,System.Int32> _OnValueChange = this._OnValueChange

		if (_OnValueChange == 0)
            goto INSN_184B822AF
        endif

		_OnValueChange.Invoke(_CurrentIndex, _CurrentIndex3) //(T1 arg1, T2 arg2)

		INSN_184B822AF:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Selector
	System.Void CheckButtons()
		ProjectM.UI.SimpleStunButton selectorPrevButton = this.SelectorPrevButton

		if (this._LoopAround != False)
		else
		    ulong local2 = 0
		    System.Boolean local3 = this._CurrentIndex > local2
		endif
        

		selectorPrevButton.interactable = local3
		ProjectM.UI.SimpleStunButton selectorNextButton = this.SelectorNextButton

		if (this._LoopAround != False)
            goto INSN_184B81B45
        endif
		System.Collections.Generic.List`1<System.String> _Keys = this._Keys
		System.Int32 _CurrentIndex = this._CurrentIndex
		_CurrentIndex += 1
		System.Boolean local9 = _CurrentIndex < 

		INSN_184B81B45:

		selectorNextButton.interactable = local9
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Selector
	System.Void UpdateSelectedIndexIndicator()
		System.Boolean _UseIndexIndicator = this._UseIndexIndicator
		ulong local2 = 0
		UnityEngine.RectTransform indexIndicatorNode = this.IndexIndicatorNode

		StunShared.UI.UIHelper.SetActive(indexIndicatorNode, _UseIndexIndicator) //(RectTransform transform, Boolean isActive)

		if (this._UseIndexIndicator != local2)
		    StunShared.UI.UI_Cache`1<ProjectM.UI.SelectorIndexIndicator> _IndexIndicatorCache = this._IndexIndicatorCache

		    _IndexIndicatorCache.StartUpdate()
		    System.Collections.Generic.List`1<System.String> _Keys = this._Keys
		    StunShared.UI.UI_Cache`1<ProjectM.UI.SelectorIndexIndicator> _IndexIndicatorCache2 = this._IndexIndicatorCache

		    if (local2 < )
		        ulong local8 = 0

		        System.Boolean element = _IndexIndicatorCache2.GetElement(local2, local8) //(T& element, Int32 index)
		        System.Boolean local10 = local2 == this._CurrentIndex

		        local2.SetSelected(local10) //(Boolean selected)
		        System.Collections.Generic.List`1<System.String> _Keys2 = this._Keys
		        local2 += 1
		    endif
            

		    _IndexIndicatorCache2.EndUpdate()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Selector
	System.Void .ctor()

		base..ctor()
		return



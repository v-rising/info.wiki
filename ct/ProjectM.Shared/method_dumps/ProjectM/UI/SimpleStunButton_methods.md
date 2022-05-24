Type: SimpleStunButton


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	StunLocalization.LocalizationKey get_NormalTooltipText()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void set_NormalTooltipText(StunLocalization.LocalizationKey value)
		this.m_NormalTooltipText = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	StunLocalization.LocalizationKey get_DisabledTooltipText()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void set_DisabledTooltipText(StunLocalization.LocalizationKey value)
		this.m_DisabledTooltipText = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Boolean get_DisableTooltip()
		System.Boolean m_DisableTooltip = this.m_DisableTooltip
		return m_DisableTooltip



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Boolean get_DoDisabledTooltip()
		System.Boolean m_NoDisabledTooltip = this.m_NoDisabledTooltip
		return m_NoDisabledTooltip



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void .ctor()
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent buttonClickedEvent = new ProjectM.UI.SimpleStunButton/ButtonClickedEvent()

		buttonClickedEvent..ctor()
		this.m_OnClick = buttonClickedEvent
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent buttonClickedEvent2 = new ProjectM.UI.SimpleStunButton/ButtonClickedEvent()

		buttonClickedEvent2..ctor()
		this.m_OnDoubleClick = buttonClickedEvent2
		ulong local5 = 0
		ProjectM.UI.ButtonTarget[] local6 = new ProjectM.UI.ButtonTarget[local5]
		this.TargetSettings = local6

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	ProjectM.UI.SimpleStunButton/ButtonClickedEvent get_onClick()
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = this.m_OnClick
		return m_OnClick



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void set_onClick(ProjectM.UI.SimpleStunButton/ButtonClickedEvent value)
		this.m_OnClick = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	ProjectM.UI.SimpleStunButton/ButtonClickedEvent get_onDoubleClick()
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnDoubleClick = this.m_OnDoubleClick
		return m_OnDoubleClick



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void set_onDoubleClick(ProjectM.UI.SimpleStunButton/ButtonClickedEvent value)
		this.m_OnDoubleClick = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void Update()

		if (this.IsHovered != False)

		    if (this.m_DisableTooltip == False)

		        UnityEngine.Transform transform = base.transform

		        UnityEngine.Vector3 position = .position
		        System.Single single = position.z

		        System.Boolean isInteractable = this.IsInteractable()

		        if (isInteractable == False)

		            if (this.m_NoDisabledTooltip == isInteractable)

		                System.Boolean isEmpty = .IsEmpty

		                if (isEmpty == False)
		                else
		                    ulong local10 = 0

		                    System.Boolean isEmpty2 = .IsEmpty

		                    if (isEmpty2 != False)
                                goto INSN_1822B59FD
                            endif
		                    StunLocalization.LocalizationKey m_NormalTooltipText = this.m_NormalTooltipText
		                endif
                        
		                ProjectM.UI.PivotPresets m_TooltipPivot = this.m_TooltipPivot
		                ulong local14 = 0

		                ProjectM.UI.TooltipManagerComponent.SetTooltip(m_NormalTooltipText, local10, m_TooltipPivot, local14) //(LocalizationKey textKey, Vector2 screenPosition, PivotPresets pivot, Nullable`1 maxWidth)
		            endif
                    
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void OnDisable()

		if (this.DisableHoverOnDisable != False)
		    this.IsHovered = False
		endif
        

		base.OnDisable()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	UnityEngine.Vector3 GetTooltipPosition()

		UnityEngine.Transform transform = il2cppMethodInfo.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void Press()

		System.Boolean isActive = this.IsActive()

		if (isActive != False)

		    System.Boolean isInteractable = this.IsInteractable()

		    if (isInteractable != False)

		        UnityEngine.UISystemProfilerApi.AddMarker("Button.onClick", this) //(String name, Object obj)
		        ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = this.m_OnClick

		        m_OnClick.Invoke()

		        this.PlayClickSound()
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void PlayClickSound()
		ProjectM.UISoundMapping m_SoundMapping = this.m_SoundMapping
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(m_SoundMapping, local4) //(Object x, Object y)

		if (boolean == False)
		    Stunlock.Fmod.FmodEvent m_ClickSound = this.m_ClickSound

		    ProjectM.Audio.UIAudio.Play(m_ClickSound) //(FmodEvent fmodEvent)
		else
		    ProjectM.UISoundType m_ClickSoundType = this.m_ClickSoundType
		    ProjectM.UISoundMapping m_SoundMapping2 = this.m_SoundMapping

		    ProjectM.Audio.UIAudio.Play(m_SoundMapping2, m_ClickSoundType) //(UISoundMapping soundMapping, UISoundType soundType)
		endif
        

		UnityEngine.Debug.LogException()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)

		if (eventData.<button>k__BackingField == 0)

		    this.Press()

		    UnityEngine.UISystemProfilerApi.AddMarker("Button.onDoubleClick", this) //(String name, Object obj)
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnDoubleClick = this.m_OnDoubleClick

		    m_OnDoubleClick.Invoke()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void OnSubmit(UnityEngine.EventSystems.BaseEventData eventData)

		this.Press()

		System.Boolean isActive = this.IsActive()

		if (isActive != False)

		    System.Boolean isInteractable = this.IsInteractable()

		    if (isInteractable != False)
		        ulong local5 = 0
		        System.Int32 2 = 2

		        this.DoStateTransition(2, local5) //(SelectionState state, Boolean instant)
		        ProjectM.UI.SimpleStunButton/<OnFinishSubmit>d__43 enumeratorInstance = new ProjectM.UI.SimpleStunButton/<OnFinishSubmit>d__43()
		        ulong local8 = 0

		        enumeratorInstance..ctor(local8) //(Int32 <>1__state)
		        enumeratorInstance.<>4__this = this

		        UnityEngine.Coroutine coroutine = base.StartCoroutine(enumeratorInstance) //(IEnumerator routine)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)

		if ( != 0)
		    ProjectM.UISoundMapping m_SoundMapping = this.m_SoundMapping
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(m_SoundMapping, local4) //(Object x, Object y)

		    if (boolean == False)
		        Stunlock.Fmod.FmodEvent m_HoverSound = this.m_HoverSound

		        ProjectM.Audio.UIAudio.Play(m_HoverSound) //(FmodEvent fmodEvent)
		    else
		        ProjectM.UISoundType m_HoverSoundType = this.m_HoverSoundType
		        ProjectM.UISoundMapping m_SoundMapping2 = this.m_SoundMapping

		        ProjectM.Audio.UIAudio.Play(m_SoundMapping2, m_HoverSoundType) //(UISoundMapping soundMapping, UISoundType soundType)
		    endif
            
		    this.IsHovered = True

		    base.OnPointerEnter(eventData) //(PointerEventData eventData)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		this.IsHovered = False

		base.OnPointerExit(eventData) //(PointerEventData eventData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton
	System.Collections.IEnumerator OnFinishSubmit()
		ProjectM.UI.SimpleStunButton/<OnFinishSubmit>d__43 enumeratorInstance = new ProjectM.UI.SimpleStunButton/<OnFinishSubmit>d__43()
		ulong local3 = 0

		enumeratorInstance..ctor(local3) //(Int32 <>1__state)
		enumeratorInstance.<>4__this = this
		return enumeratorInstance
		throw new System.NullReferenceException()



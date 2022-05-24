Type: StunHovereableButton


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunHovereableButton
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

	Declaring Type: ProjectM.UI.StunHovereableButton
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)
		this.Hovered = True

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

	Declaring Type: ProjectM.UI.StunHovereableButton
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		this.Hovered = False
		this.IsHovered = False

		base.OnPointerExit(eventData) //(PointerEventData eventData)
		return



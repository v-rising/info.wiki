Type: TMP_LinkClickHandler


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TMP_LinkClickHandler
	ProjectM.UI.LinkClickedEvent get_onLinkClicked()
		ProjectM.UI.LinkClickedEvent onLinkClicked = this.<onLinkClicked>k__BackingField
		return onLinkClicked



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TMP_LinkClickHandler
	System.Void set_onLinkClicked(ProjectM.UI.LinkClickedEvent value)
		this.<onLinkClicked>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TMP_LinkClickHandler
	System.Void Awake()

		TMPro.TMP_Text component = base.GetComponent<TMPro.TMP_Text>()
		this._TextElement = component



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TMP_LinkClickHandler
	System.Void OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)
		TMPro.TMP_Text _TextElement = this._TextElement
		ulong local3 = 0

		UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		System.Single single = mousePosition.z

		System.Int32 int32 = TMPro.TMP_TextUtilities.FindIntersectingLink()

		if (int32 != -1)
		    TMPro.TMP_Text _TextElement2 = this._TextElement
		    TMPro.TMP_TextInfo m_textInfo = _TextElement2.m_textInfo
		    TMPro.TMP_LinkInfo[] linkInfo = m_textInfo.linkInfo
		    ProjectM.UI.LinkClickedEvent onLinkClicked = this.<onLinkClicked>k__BackingField
		    TMPro.TMP_LinkInfo tMP_LinkInfo = linkInfo[int32]

		    if (onLinkClicked != 0)

		        System.String linkID = .GetLinkID()

		        onLinkClicked.Invoke(linkID) //(T0 arg0)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TMP_LinkClickHandler
	System.Void .ctor()
		ProjectM.UI.LinkClickedEvent linkClickedEvent = new ProjectM.UI.LinkClickedEvent()

		linkClickedEvent..ctor()
		this.<onLinkClicked>k__BackingField = linkClickedEvent

		base..ctor()
		return



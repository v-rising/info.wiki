Type: HUDChatWindow


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDChatWindow
	StunShared.UI.UI_Cache`1<ProjectM.UI.ChatMessageLine> get_ChatLines()
		StunShared.UI.UI_Cache`1<ProjectM.UI.ChatMessageLine> _ChatLines = this._ChatLines
		return _ChatLines



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDChatWindow
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDChatWindow
	System.Void Initialize()
		StunShared.UI.UI_Cache`1<ProjectM.UI.ChatMessageLine> uI_Cache = new StunShared.UI.UI_Cache`1<ProjectM.UI.ChatMessageLine>()

		uI_Cache..ctor()
		this._ChatLines = uI_Cache



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDChatWindow
	System.Void ClearInputText()
		TMPro.TMP_InputField chatInputField = this.ChatInputField

		chatInputField.SetTextWithoutNotify("") //(String input)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDChatWindow
	System.Void FocusInputField()
		TMPro.TMP_InputField chatInputField = this.ChatInputField

		chatInputField.Select()
		TMPro.TMP_InputField chatInputField2 = this.ChatInputField

		chatInputField2.ActivateInputField()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDChatWindow
	System.Void SetPlaceholderMode(ProjectM.Network.ChatMessageType type, System.String whisperUserName)
		System.Int32 local3 = type.value__
		ulong local4 = 0

		if (local3 <= 5)
		     += constant7
		    LocalizedText placeholderText = this.PlaceholderText
		    LocalizedText placeholderText2 = this.PlaceholderText

		    [instruction error - managed method being called is null]
		    System.Int64 local11 = 1
		    StunLocalization.LocalizedKeyValue[] local12 = new StunLocalization.LocalizedKeyValue[1]

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    local12[0] = constant14
		    local12[0] = local16
		    local12[0] = local17
		    local12[0] = local18

		    [instruction error - managed method being called is null]
		    LocalizedText placeholderText3 = this.PlaceholderText

		    placeholderText3.Set()
		endif
        
		return
		LocalizedText placeholderText4 = this.PlaceholderText
		LocalizedText placeholderText5 = this.PlaceholderText

		placeholderText5.Set()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDChatWindow
	System.String MessageTypeString(ProjectM.Network.ServerChatMessageType messageType)
		System.Int32 local2 = messageType.value__
		System.Int32 local3 = local2 - 1

		if (local3 <= 6)
		     += constant5

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]
		    //UNKNOWN CLASS OFFSET READ HERE
		else
		endif
        
		return "?"
		System.Int64 local15 = 0xB8FDEA02
		 += local15



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDChatWindow
	System.Void .ctor()

		base..ctor()
		return



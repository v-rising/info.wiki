Type: SessionArchiveMessage


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.Void add_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Combine(propertyChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1834946F3
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_1834946F3:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183494793
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_183494793:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.String get_Key()
		System.String Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.Void set_Key(System.String value)
		this.<Key>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.Void set_ReceivedTime(System.DateTime value)
		this.<ReceivedTime>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.Void set_Message(System.String value)
		this.<Message>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.Void set_Language(System.String value)
		this.<Language>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.Void set_ChannelSession(VivoxUnity.IChannelSession value)
		this.<ChannelSession>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.Void set_Sender(VivoxUnity.AccountId value)
		this.<Sender>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.Void set_FromSelf(System.Boolean value)
		this.<FromSelf>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.Void set_QueryId(System.String value)
		this.<QueryId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.Void set_MessageId(System.String value)
		this.<MessageId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.SessionArchiveMessage
	System.Void .ctor()

		base..ctor()
		return



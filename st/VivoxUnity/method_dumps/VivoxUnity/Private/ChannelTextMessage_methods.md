Type: ChannelTextMessage


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.Void add_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Combine(propertyChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18196BAD3
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_18196BAD3:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18196BB73
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_18196BB73:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.String get_Key()
		System.String Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.Void set_Key(System.String value)
		this.<Key>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.Void set_ReceivedTime(System.DateTime value)
		this.<ReceivedTime>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.Void set_Message(System.String value)
		this.<Message>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.Void set_Language(System.String value)
		this.<Language>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.Void set_ChannelSession(VivoxUnity.IChannelSession value)
		this.<ChannelSession>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.Void set_Sender(VivoxUnity.AccountId value)
		this.<Sender>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.Void set_FromSelf(System.Boolean value)
		this.<FromSelf>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.Void set_ApplicationStanzaNamespace(System.String value)
		this.<ApplicationStanzaNamespace>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.Void set_ApplicationStanzaBody(System.String value)
		this.<ApplicationStanzaBody>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelTextMessage
	System.Void .ctor()

		base..ctor()
		return



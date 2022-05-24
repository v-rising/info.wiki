Type: TranscribedMessage


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TranscribedMessage
	System.Void .ctor(VivoxUnity.AccountId sender, System.String message, System.String key, System.String language, VivoxUnity.IChannelSession channelSession, System.Boolean fromSelf, System.Nullable`1<System.DateTime> receivedTime)
		ulong local8 = 0

		base.FieldGetter(local8, message, key) //(String typeName, String fieldName, Object& val)

		if (constant6 != 0)
		else
		    ulong local9 = 0

		    System.DateTime now = System.DateTime.Now
		endif
        
		this.<ReceivedTime>k__BackingField = now
		this.<Sender>k__BackingField = sender
		this.<Message>k__BackingField = message
		this.<Key>k__BackingField = key
		this.<Language>k__BackingField = 0
		this.<ChannelSession>k__BackingField = 0
		this.<FromSelf>k__BackingField = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TranscribedMessage
	System.Void add_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Combine(propertyChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183495D63
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_183495D63:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TranscribedMessage
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183495E03
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_183495E03:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TranscribedMessage
	System.String get_Key()
		System.String Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TranscribedMessage
	System.Void set_Key(System.String value)
		this.<Key>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TranscribedMessage
	System.Void set_ReceivedTime(System.DateTime value)
		this.<ReceivedTime>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TranscribedMessage
	System.Void set_Message(System.String value)
		this.<Message>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TranscribedMessage
	System.Void set_Language(System.String value)
		this.<Language>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TranscribedMessage
	System.Void set_ChannelSession(VivoxUnity.IChannelSession value)
		this.<ChannelSession>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TranscribedMessage
	System.Void set_Sender(VivoxUnity.AccountId value)
		this.<Sender>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TranscribedMessage
	System.Void set_FromSelf(System.Boolean value)
		this.<FromSelf>k__BackingField = value
		return



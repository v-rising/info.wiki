Type: TTSVoice


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TTSVoice
	System.UInt32 get_Key()
		System.UInt32 Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TTSVoice
	System.Void add_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Combine(propertyChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183494D23
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_183494D23:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TTSVoice
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183494DC3
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_183494DC3:



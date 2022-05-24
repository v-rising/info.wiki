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
                goto INSN_1819735A3
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_1819735A3:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TTSVoice
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_181973643
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_181973643:



Type: TTSMessage


	Generated Pseudocode:

	Declaring Type: VivoxUnity.TTSMessage
	System.Void set_State(VivoxUnity.TTSMessageState value)
		System.Int32 local2 = value.value__
		this._state = local2

		this.OnPropertyChanged("State") //(String propertyName)
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.TTSMessage
	System.Void set_NumConsumers(System.UInt32 value)
		this._numConsumers = value

		this.OnPropertyChanged("NumConsumers") //(String propertyName)
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.TTSMessage
	System.Void set_Duration(System.Double value)

		this.OnPropertyChanged("Duration") //(String propertyName)
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.TTSMessage
	System.UInt32 get_Key()
		System.UInt32 _key = this._key
		return _key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.TTSMessage
	System.Void OnPropertyChanged(System.String propertyName)

		if (constant1 == 0)
		endif
        
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		if (propertyChanged == 0)
            goto INSN_181973402
        endif
		System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		propertyChangedEventArgs..ctor(propertyName) //(String propertyName)

		propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)

		INSN_181973402:
		return



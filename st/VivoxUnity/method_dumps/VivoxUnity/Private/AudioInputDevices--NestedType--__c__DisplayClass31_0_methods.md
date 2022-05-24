Type: <>c__DisplayClass31_0


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass31_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass31_0
	System.Void <BeginSetActiveDevice>b__0(System.IAsyncResult ar)
		ulong local3 = 0
		VivoxUnity.Private.AudioInputDevices <>4__this = this.<>4__this
		VivoxUnity.VxClient _client = <>4__this._client

		vx_resp_base_t vx_resp_base_t = _client.EndIssueRequest(ar) //(IAsyncResult result)
		VivoxUnity.Private.AudioInputDevices <>4__this2 = this.<>4__this
		VivoxUnity.Private.AudioDevice _activeDevice = <>4__this2._activeDevice
		System.String Key = _activeDevice.<Key>k__BackingField
		VivoxUnity.IAudioDevice device = this.device

		[instruction error - managed method being called is null]

		if (<>4__this2 == 0)
		    VivoxUnity.Private.AudioInputDevices <>4__this3 = this.<>4__this
		    VivoxUnity.IAudioDevice device2 = this.device

		    if (device2 != 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local16 = 0

		        if (device2 == 0)
                    goto INSN_183CFCE73
                endif
		    endif
            
		    <>4__this3._activeDevice = local3
		    VivoxUnity.Private.AudioInputDevices <>4__this4 = this.<>4__this
		    VivoxUnity.Private.AudioDevice _activeDevice2 = <>4__this4._activeDevice
		    VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> _devices = <>4__this4._devices

		    if (_activeDevice2 == <>4__this4)
                goto INSN_183CFCC4C
            endif
		    VivoxUnity.Private.AudioInputDevices <>4__this5 = this.<>4__this
		    VivoxUnity.Private.AudioDevice _activeDevice3 = <>4__this5._activeDevice
		    VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> _devices2 = <>4__this5._devices
		    VivoxUnity.Private.AudioInputDevices <>4__this6 = this.<>4__this

		    if (_activeDevice3 == <>4__this5)
                goto INSN_183CFCBC0
            endif
		    VivoxUnity.Private.AudioDevice audioDevice = new VivoxUnity.Private.AudioDevice()

		    audioDevice..ctor()
		    VivoxUnity.IAudioDevice device3 = this.device
		    audioDevice.<Key>k__BackingField = audioDevice
		    VivoxUnity.IAudioDevice device4 = this.device
		    audioDevice.<Name>k__BackingField = audioDevice
		    <>4__this6._effectiveDevice = audioDevice

		    INSN_183CFCBC0:
		      = new ()

		    audioDevice..ctor()
		    VivoxUnity.Private.AudioInputDevices <>4__this7 = this.<>4__this
		    VivoxUnity.Private.AudioDevice _currentCommunicationDevice = <>4__this7._currentCommunicationDevice
		    System.String Key2 = _currentCommunicationDevice.<Key>k__BackingField
		    audioDevice.<Key>k__BackingField = Key2
		    VivoxUnity.Private.AudioInputDevices <>4__this8 = this.<>4__this
		    VivoxUnity.Private.AudioDevice _currentCommunicationDevice2 = <>4__this8._currentCommunicationDevice
		    System.String Name = _currentCommunicationDevice2.<Name>k__BackingField
		    audioDevice.<Name>k__BackingField = Name
		    <>4__this6._effectiveDevice = audioDevice

		    INSN_183CFCC4C:
		    VivoxUnity.Private.AudioInputDevices <>4__this9 = this.<>4__this
		    VivoxUnity.Private.AudioDevice audioDevice2 = new VivoxUnity.Private.AudioDevice()

		    audioDevice2..ctor()
		    VivoxUnity.Private.AudioInputDevices <>4__this10 = this.<>4__this
		    VivoxUnity.Private.AudioDevice _currentSystemDevice = <>4__this10._currentSystemDevice
		    System.String Key3 = _currentSystemDevice.<Key>k__BackingField
		    audioDevice2.<Key>k__BackingField = Key3
		    VivoxUnity.Private.AudioInputDevices <>4__this11 = this.<>4__this
		    VivoxUnity.Private.AudioDevice _currentSystemDevice2 = <>4__this11._currentSystemDevice
		    System.String Name2 = _currentSystemDevice2.<Name>k__BackingField
		    audioDevice2.<Name>k__BackingField = Name2
		    <>4__this9._effectiveDevice = audioDevice2
		    VivoxUnity.Private.AudioInputDevices <>4__this12 = this.<>4__this
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = <>4__this12.PropertyChanged

		    if (propertyChanged == 0)
                goto INSN_183CFCD26
            endif
		    System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		    propertyChangedEventArgs..ctor("EffectiveDevice") //(String propertyName)

		    propertyChanged.Invoke(<>4__this12, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)

		    INSN_183CFCD26:
		    VivoxUnity.AsyncNoResult result = this.result

		    result.SetComplete()
		else
		    ulong local57 = 0

		    VivoxUnity.VivoxDebug instance = VivoxUnity.VivoxDebug.Instance

		    System.Type type = local57.GetType()

		    System.String name = type.Name

		    System.String string = System.String.Format()

		    instance.VxExceptionMessage(string) //(String message)

		    instance.SetComplete()
		    ulong local66 = 0

		    VivoxUnity.VivoxDebug instance2 = VivoxUnity.VivoxDebug.Instance

		    if (instance2.throwInternalExcepetions != False)
                goto INSN_183CFCE9A
            endif
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183CFCE73:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183CFCE9A:



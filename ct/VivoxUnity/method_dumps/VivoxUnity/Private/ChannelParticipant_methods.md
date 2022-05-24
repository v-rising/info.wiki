Type: ChannelParticipant


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Boolean get__internalMute()
		System.Boolean _localMute = this._localMute
		return _localMute



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void set__internalMute(System.Boolean value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		this._localMute = value

		if (propertyChanged != 0)
		    System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		    propertyChangedEventArgs..ctor("LocalMute") //(String propertyName)

		    propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void set__internalVolumeAdjustment(System.Int32 value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		this._localVolumeAdjustment = "LocalVolumeAdjustment"

		if (propertyChanged != 0)
		    System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		    propertyChangedEventArgs..ctor("LocalVolumeAdjustment") //(String propertyName)

		    propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void .ctor(VivoxUnity.Private.ChannelSession parent, vx_evt_participant_added_t theEvent)

		base..ctor()
		this._parent = parent

		System.Int32 is_current_user = theEvent.is_current_user
		System.Boolean local6 = is_current_user != 0
		this.<IsSelf>k__BackingField = local6

		System.String participant_uri = theEvent.participant_uri
		this.<Key>k__BackingField = participant_uri

		System.String participant_uri2 = theEvent.participant_uri

		System.String displayname = theEvent.displayname
		VivoxUnity.AccountId accountId = new VivoxUnity.AccountId()

		accountId..ctor(participant_uri2, displayname) //(String uri, String displayname)
		this.<Account>k__BackingField = accountId
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void add_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Combine(propertyChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183488993
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_183488993:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183488A43
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_183488A43:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Boolean get_IsSelf()
		System.Boolean IsSelf = this.<IsSelf>k__BackingField
		return IsSelf



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	VivoxUnity.AccountId get_Account()
		VivoxUnity.AccountId Account = this.<Account>k__BackingField
		return Account



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.String get_Key()
		System.String Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Boolean get_SpeechDetected()
		System.Boolean _speechDetected = this._speechDetected
		return _speechDetected



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void set_SpeechDetected(System.Boolean value)

		if (this._speechDetected != value)
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		    this._speechDetected = value

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("SpeechDetected") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void set_IsMutedForAll(System.Boolean value)

		if (this._isMutedForEveryone != value)
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		    this._isMutedForEveryone = value

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("IsMutedForAll") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Boolean get_LocalMute()
		System.Boolean _localMute = this._localMute
		return _localMute



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void set_LocalMute(System.Boolean value)
		VivoxUnity.Private.ChannelParticipant/<>c__DisplayClass43_0 enumeratorInstance = new VivoxUnity.Private.ChannelParticipant/<>c__DisplayClass43_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.value = value

		if (this._localMute != value)
		    vx_req_session_set_participant_mute_for_me_t vx_req_session_set_participant_mute_for_me_t = new vx_req_session_set_participant_mute_for_me_t()

		    vx_req_session_set_participant_mute_for_me_t..ctor()
		    ulong local6 = 0
		    System.Boolean local7 = enumeratorInstance.value != local6

		    vx_req_session_set_participant_mute_for_me_t.mute = local7
		    VivoxUnity.AccountId Account = this.<Account>k__BackingField

		    System.String string = Account.ToString()

		    vx_req_session_set_participant_mute_for_me_t.participant_uri = string
		    VivoxUnity.Private.ChannelSession _parent = this._parent
		    System.String _sessionHandle = _parent._sessionHandle

		    vx_req_session_set_participant_mute_for_me_t.session_handle = _sessionHandle
		    enumeratorInstance.request = vx_req_session_set_participant_mute_for_me_t
		    ulong local15 = 0

		    VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		    vx_req_session_set_participant_mute_for_me_t request = enumeratorInstance.request

		    vx_req_base_t base_ = request.base_
		    System.AsyncCallback asyncCallback = new System.AsyncCallback()

		    asyncCallback..ctor(enumeratorInstance, {'<set_LocalMute>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.IAsyncResult iAsyncResult = instance.BeginIssueRequest(base_, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void set_InText(System.Boolean value)

		if (this._textActive != value)
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		    this._textActive = value

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("InText") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void set_InAudio(System.Boolean value)

		if (this._audioActive != value)
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		    this._audioActive = value

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("InAudio") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void set_UnavailableCaptureDevice(System.Boolean value)

		if (this._unavailableCaptureDevice != value)
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		    this._unavailableCaptureDevice = value

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("UnavailableCaptureDevice") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void set_UnavailableRenderDevice(System.Boolean value)

		if (this._unavailableRenderDevice != value)
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		    this._unavailableRenderDevice = value

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("UnavailableRenderDevice") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelParticipant
	System.Void set_AudioEnergy(System.Double value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		if (propertyChanged != 0)
		    System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		    propertyChangedEventArgs..ctor("AudioEnergy") //(String propertyName)

		    propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		endif
        
		return



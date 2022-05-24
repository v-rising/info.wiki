Type: ChannelSession


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void add_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Combine(propertyChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18196B7A3
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_18196B7A3:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18196B843
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_18196B843:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Boolean AlreadyDone(System.Boolean connect, VivoxUnity.ConnectionState state)

		if (connect == False)

		    if (state != 0)
		        System.Boolean local3 = state == 3
		        return local3
		    endif
            

		    if (state != 2)
                goto INSN_18196770A
            endif
		endif
        
		return True

		INSN_18196770A:
		System.Boolean local4 = state == 1
		return local4



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void AssertSessionNotDeleted()
		return

		System.Type type = base.GetType()
		throw new System.NullReferenceException()

		System.String string = System.String.Concat()
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void CheckSessionConnection()

		if (this._audioState != 1)

		    if (this._textState != 1)
		        VivoxUnity.Private.LoginSession _loginSession = this._loginSession
		        VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants = this._participants
		        VivoxUnity.AccountId Key = _loginSession.<Key>k__BackingField

		        System.String string = Key.ToString()
		        ulong local5 = 0

		        if (local5 < local6)
		            local5 += local5

		            if (local5 == local6)
                        goto INSN_1819680C8
                    endif
		            local5 += 1
		        endif
                
		          = string.

		        if (string == 0)
                    goto INSN_1819680B8
                endif
		        System.Int32 2 = 2

		        this.ChannelState = 2

		        INSN_1819680B8:
		    endif
            
		    return

		    INSN_1819680C8:
		    il2cppMethodInfo += il2cppMethodInfo
		     += 328
		     += 
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void .ctor(VivoxUnity.Private.LoginSession loginSession, VivoxUnity.ChannelId channelId, System.String groupId)
		VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> readWriteDictionary = new VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant>()

		readWriteDictionary..ctor()
		this._participants = readWriteDictionary
		VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IChannelTextMessage> readWriteQueue = new VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IChannelTextMessage>()

		readWriteQueue..ctor()
		this._messageLog = readWriteQueue
		VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.ISessionArchiveMessage> readWriteQueue2 = new VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.ISessionArchiveMessage>()

		readWriteQueue2..ctor()
		this._sessionArchive = readWriteQueue2
		VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.ITranscribedMessage> readWriteQueue3 = new VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.ITranscribedMessage>()

		readWriteQueue3..ctor()
		this._transcribedLog = readWriteQueue3
		VivoxUnity.Private.ArchiveQueryResult archiveQueryResult = new VivoxUnity.Private.ArchiveQueryResult()

		archiveQueryResult..ctor()
		this._sessionArchiveResult = archiveQueryResult

		base..ctor()

		if (loginSession != 0)

		    if (channelId != 0)
		        System.String _name = channelId._name

		        [instruction error - managed method being called is null]

		        if (archiveQueryResult != 0)
		            System.String _domain = channelId._domain

		            [instruction error - managed method being called is null]

		            if (archiveQueryResult != 0)
		                System.String _issuer = channelId._issuer

		                [instruction error - managed method being called is null]

		                if (archiveQueryResult != 0)
                            goto INSN_18196B6C4
                        endif
		            endif
                    
		            this._loginSession = loginSession
		            this.<Key>k__BackingField = channelId
		            this.<GroupId>k__BackingField = groupId
		            System.String _accountHandle = loginSession._accountHandle

		            System.String string = System.String.Format("{0}_{1}", _accountHandle, channelId) //(String format, Object arg0, Object arg1)
		            this._sessionHandle = string
		            ulong local20 = 0

		            VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		            VivoxUnity.VxClient/HandleEventMessage handleEventMessage = new VivoxUnity.VxClient/HandleEventMessage()

		            handleEventMessage..ctor(this, {'InstanceOnEventMessageReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		            instance.add_EventMessageReceived(handleEventMessage) //(HandleEventMessage value)
		            VivoxUnity.Private.LoginSession _loginSession = this._loginSession
		            System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		            propertyChangedEventHandler..ctor(this, {'InstanceOnLoginSessionPropertyChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		            System.Delegate delegate = System.Delegate.Combine()

		            if (delegate == 0)
                        goto INSN_18196B63B
                    endif

		            if (delegate == 0)
                        goto INSN_18196B6B2
                    endif

		            INSN_18196B63B:

		            if (delegate != _loginSession)
                        goto INSN_18196B610
                    endif
		            return
		        endif
                
		        System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		        argumentNullException..ctor("loginSession") //(String paramName)
		    endif
            
		    System.ArgumentNullException argumentNullException2 = new System.ArgumentNullException()

		    argumentNullException2..ctor("channelId") //(String paramName)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void InstanceOnLoginSessionPropertyChanged(System.Object sender, System.ComponentModel.PropertyChangedEventArgs args)

		System.String propertyName = args.PropertyName

		[instruction error - managed method being called is null]

		if (propertyName != 0)
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("IsTransmitting") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void InstanceOnEventMessageReceived(vx_evt_base_t eventMessage)

		vx_event_type type = eventMessage.type

		if (type > 28)

		    if (type == 43)

		        this.HandleSessionArchiveMessage(eventMessage) //(vx_evt_base_t eventMessage)
		        return
		    endif
            

		    if (type != 44)
                goto INSN_18196A831
            endif

		    this.HandleSessionArchiveQueryEnd(eventMessage) //(vx_evt_base_t eventMessage)
		    return

		    INSN_18196A831:

		    if (type != 48)
                goto INSN_18196AA05
            endif

		    this.HandleSessionTranscribedMessage()
		    return
		endif
        

		if (type != 10)
            goto INSN_18196A879
        endif

		this.HandleSessionMessage(eventMessage) //(vx_evt_base_t eventMessage)
		return

		INSN_18196A879:

		if (type > 8)
            goto INSN_18196AA05
        endif
		this += constant16

		this.HandleMediaStreamUpdated()
		return
		ulong local18 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant33' (constant value of type System.IntPtr)}, local18) //(IntPtr value1, IntPtr value2)
		vx_evt_text_stream_updated_t vx_evt_text_stream_updated_t = new vx_evt_text_stream_updated_t()
		ulong local22 = 0

		vx_evt_text_stream_updated_t..ctor({'constant33' (constant value of type System.IntPtr)}, local22) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String session_handle = vx_evt_text_stream_updated_t.session_handle
		System.String _sessionHandle = this._sessionHandle

		System.Boolean boolean2 = System.String.op_Inequality(session_handle, _sessionHandle) //(String a, String b)

		if (boolean2 != False)
            goto INSN_18196AA05
        endif

		vx_session_text_state state = vx_evt_text_stream_updated_t.state

		if (state == 1)
            goto INSN_18196AA15
        endif

		vx_session_text_state state2 = vx_evt_text_stream_updated_t.state

		if (state2 != 0)
            goto INSN_18196AA05
        endif
		ulong local33 = 0

		this.TextState = local33

		INSN_18196AA05:
		return

		INSN_18196AA15:
		System.Int32 2 = 2

		this.HandleSessionRemoved()
		return

		this.HandleParticipantAdded()
		return
		ulong local46 = 0

		System.Boolean boolean3 = System.IntPtr.op_Equality({'constant65' (constant value of type System.IntPtr)}, local46) //(IntPtr value1, IntPtr value2)
		vx_evt_participant_removed_t vx_evt_participant_removed_t = new vx_evt_participant_removed_t()
		ulong local50 = 0

		vx_evt_participant_removed_t..ctor({'constant65' (constant value of type System.IntPtr)}, local50) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String session_handle2 = vx_evt_participant_removed_t.session_handle
		System.String _sessionHandle2 = this._sessionHandle

		System.Boolean boolean4 = System.String.op_Inequality(session_handle2, _sessionHandle2) //(String a, String b)

		if (boolean4 != False)
            goto INSN_18196AA05
        endif
		VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants = this._participants

		System.String participant_uri = vx_evt_participant_removed_t.participant_uri

		System.Boolean boolean5 = _participants.Remove(participant_uri) //(TK key)
		return

		_participants.HandleParticipantUpdated()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void HandleParticipantAdded(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local12 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant22' (constant value of type System.IntPtr)}, local12) //(IntPtr value1, IntPtr value2)
		vx_evt_participant_added_t vx_evt_participant_added_t = new vx_evt_participant_added_t()
		ulong local16 = 0

		vx_evt_participant_added_t..ctor({'constant22' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String session_handle = vx_evt_participant_added_t.session_handle
		System.String _sessionHandle = this._sessionHandle

		System.Boolean boolean2 = System.String.op_Inequality(session_handle, _sessionHandle) //(String a, String b)

		if (boolean2 == False)
		    VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants = this._participants

		    System.String participant_uri = vx_evt_participant_added_t.participant_uri
		    VivoxUnity.Private.ChannelParticipant channelParticipant = new VivoxUnity.Private.ChannelParticipant()

		    channelParticipant..ctor()
		    channelParticipant._parent = this

		    System.Int32 is_current_user = vx_evt_participant_added_t.is_current_user
		    System.Boolean local29 = is_current_user != 0
		    channelParticipant.<IsSelf>k__BackingField = local29

		    System.String participant_uri2 = vx_evt_participant_added_t.participant_uri
		    channelParticipant.<Key>k__BackingField = participant_uri2

		    System.String participant_uri3 = vx_evt_participant_added_t.participant_uri

		    System.String displayname = vx_evt_participant_added_t.displayname
		    VivoxUnity.AccountId accountId = new VivoxUnity.AccountId()

		    accountId..ctor(participant_uri3, displayname) //(String uri, String displayname)
		    channelParticipant.<Account>k__BackingField = accountId

		    _participants.set_Item(participant_uri, channelParticipant) //(TK key, TI value)
		    VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants2 = this._participants

		    System.String participant_uri4 = vx_evt_participant_added_t.participant_uri

		    VivoxUnity.IParticipant item = _participants2.Item

		    if (item != 0)

		        this.CheckSessionConnection()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void HandleParticipantRemoved(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local12 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant19' (constant value of type System.IntPtr)}, local12) //(IntPtr value1, IntPtr value2)
		vx_evt_participant_removed_t vx_evt_participant_removed_t = new vx_evt_participant_removed_t()
		ulong local16 = 0

		vx_evt_participant_removed_t..ctor({'constant19' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String session_handle = vx_evt_participant_removed_t.session_handle
		System.String _sessionHandle = this._sessionHandle

		System.Boolean boolean2 = System.String.op_Inequality(session_handle, _sessionHandle) //(String a, String b)

		if (boolean2 == False)
		    VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants = this._participants

		    System.String participant_uri = vx_evt_participant_removed_t.participant_uri

		    System.Boolean boolean3 = _participants.Remove(participant_uri) //(TK key)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void HandleParticipantUpdated(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local3 = 0
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant21' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)
		vx_evt_participant_updated_t vx_evt_participant_updated_t = new vx_evt_participant_updated_t()
		ulong local15 = 0

		vx_evt_participant_updated_t..ctor({'constant21' (constant value of type System.IntPtr)}, local15) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String session_handle = vx_evt_participant_updated_t.session_handle
		System.String _sessionHandle = this._sessionHandle

		System.Boolean boolean2 = System.String.op_Inequality(session_handle, _sessionHandle) //(String a, String b)

		if (boolean2 == False)
		    VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants = this._participants

		    System.String participant_uri = vx_evt_participant_updated_t.participant_uri

		    System.Boolean boolean3 = _participants.ContainsKey(participant_uri) //(TK key)

		    if (boolean3 != False)
		        VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants2 = this._participants

		        System.String participant_uri2 = vx_evt_participant_updated_t.participant_uri

		        VivoxUnity.IParticipant item = _participants2.Item

		        if (item != 0)
		            //UNKNOWN CLASS OFFSET READ HERE
		            ulong local29 = 0
		        endif
                

		        System.Int32 is_moderator_muted = vx_evt_participant_updated_t.is_moderator_muted
		        System.Boolean local32 = is_moderator_muted != 0

		        if ( == local32)
                    goto INSN_1819690A4
                endif
		          = local3.
		        local3. = local32

		        if (this == 0)
                    goto INSN_1819690A4
                endif
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("IsMutedForAll") //(String propertyName)

		        [instruction error - managed method being called is null]

		        INSN_1819690A4:

		        System.Int32 is_speaking = vx_evt_participant_updated_t.is_speaking
		        System.Boolean local38 = is_speaking != 0

		        if ( == local38)
                    goto INSN_18196911E
                endif
		          = local3.
		        local3. = local38

		        if (this == 0)
                    goto INSN_18196911E
                endif
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs2 = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs2..ctor("SpeechDetected") //(String propertyName)

		        [instruction error - managed method being called is null]

		        INSN_18196911E:

		        System.Int32 active_media = vx_evt_participant_updated_t.active_media

		        if ( == active_media)
                    goto INSN_181969198
                endif
		          = local3.
		        local3. = active_media

		        if (this == 0)
                    goto INSN_181969198
                endif
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs3 = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs3..ctor("InAudio") //(String propertyName)

		        [instruction error - managed method being called is null]

		        INSN_181969198:

		        System.Int32 active_media2 = vx_evt_participant_updated_t.active_media

		        if ( == active_media2)
                    goto INSN_181969214
                endif
		          = local3.
		        local3. = active_media2

		        if (this == 0)
                    goto INSN_181969214
                endif
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs4 = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs4..ctor("InText") //(String propertyName)

		        [instruction error - managed method being called is null]

		        INSN_181969214:

		        System.Double energy = vx_evt_participant_updated_t.energy
		          = local3.

		        if (this == 0)
                    goto INSN_181969296
                endif
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs5 = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs5..ctor("AudioEnergy") //(String propertyName)

		        [instruction error - managed method being called is null]

		        INSN_181969296:

		        System.Int32 volume = vx_evt_participant_updated_t.volume
		          = local3.
		        local3. = "LocalVolumeAdjustment"

		        if (this == 0)
                    goto INSN_181969310
                endif
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs6 = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs6..ctor("LocalVolumeAdjustment") //(String propertyName)

		        [instruction error - managed method being called is null]

		        INSN_181969310:

		        System.Int32 is_muted_for_me = vx_evt_participant_updated_t.is_muted_for_me
		          = local3.
		        System.Boolean local64 = is_muted_for_me != 0
		        local3. = local64

		        if (this == 0)
                    goto INSN_181969387
                endif
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs7 = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs7..ctor("LocalMute") //(String propertyName)

		        [instruction error - managed method being called is null]

		        INSN_181969387:

		        System.Int32 has_unavailable_capture_device = vx_evt_participant_updated_t.has_unavailable_capture_device
		        System.Boolean local70 = has_unavailable_capture_device != 0

		        if ( == local70)
                    goto INSN_181969401
                endif
		          = local3.
		        local3. = local70

		        if (this == 0)
                    goto INSN_181969401
                endif
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs8 = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs8..ctor("UnavailableCaptureDevice") //(String propertyName)

		        [instruction error - managed method being called is null]

		        INSN_181969401:

		        System.Int32 has_unavailable_render_device = vx_evt_participant_updated_t.has_unavailable_render_device
		        System.Boolean local76 = has_unavailable_render_device != 0

		        if ( == local76)
                    goto INSN_18196947B
                endif
		          = local3.
		        local3. = local76

		        if (vx_evt_participant_updated_t == 0)
                    goto INSN_18196947B
                endif
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs9 = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs9..ctor("UnavailableRenderDevice") //(String propertyName)

		        [instruction error - managed method being called is null]
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void HandleMediaStreamUpdated(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local4 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local4) //(IntPtr value1, IntPtr value2)
		vx_evt_media_stream_updated_t vx_evt_media_stream_updated_t = new vx_evt_media_stream_updated_t()

		vx_evt_media_stream_updated_t..ctor()
		vx_evt_media_stream_updated_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_evt_media_stream_updated_t.swigCPtr = swigCPtr

		System.Boolean boolean2 = System.String.op_Inequality()

		if (boolean2 == False)

		    vx_session_media_state state = vx_evt_media_stream_updated_t.state

		    if (state == 2)
                goto INSN_18196893E
            endif

		    vx_session_media_state state2 = vx_evt_media_stream_updated_t.state

		    if (state2 == 1)
		        ulong local20 = 0

		        this.AudioState = local20
		    endif
            
		    return

		    INSN_18196893E:
		    System.Int32 2 = 2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void HandleTextStreamUpdated(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local12 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local12) //(IntPtr value1, IntPtr value2)
		vx_evt_text_stream_updated_t vx_evt_text_stream_updated_t = new vx_evt_text_stream_updated_t()
		ulong local16 = 0

		vx_evt_text_stream_updated_t..ctor({'constant16' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String session_handle = vx_evt_text_stream_updated_t.session_handle
		System.String _sessionHandle = this._sessionHandle

		System.Boolean boolean2 = System.String.op_Inequality(session_handle, _sessionHandle) //(String a, String b)

		if (boolean2 == False)

		    vx_session_text_state state = vx_evt_text_stream_updated_t.state

		    if (state == 1)
                goto INSN_18196A7A8
            endif

		    vx_session_text_state state2 = vx_evt_text_stream_updated_t.state

		    if (state2 == 0)
		        ulong local27 = 0

		        this.TextState = local27
		    endif
            
		    return

		    INSN_18196A7A8:
		    System.Int32 2 = 2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void HandleSessionRemoved(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local12 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant21' (constant value of type System.IntPtr)}, local12) //(IntPtr value1, IntPtr value2)
		vx_evt_session_removed_t vx_evt_session_removed_t = new vx_evt_session_removed_t()
		ulong local16 = 0

		vx_evt_session_removed_t..ctor({'constant21' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String session_handle = vx_evt_session_removed_t.session_handle
		System.String _sessionHandle = this._sessionHandle

		System.Boolean boolean2 = System.String.op_Inequality(session_handle, _sessionHandle) //(String a, String b)

		if (boolean2 == False)

		    if (this._audioState != 0)
		        System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		        this._audioState = 0

		        if (propertyChanged != 0)
		            System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		            propertyChangedEventArgs..ctor("AudioState") //(String propertyName)

		            propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		        endif
                

		        if (this._textState == 0)
                    goto INSN_18196A1F9
                endif
		        System.ComponentModel.PropertyChangedEventHandler propertyChanged2 = this.PropertyChanged
		        this._textState = 0

		        if (propertyChanged2 == 0)
                    goto INSN_18196A1F9
                endif
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs2 = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs2..ctor("TextState") //(String propertyName)

		        propertyChanged2.Invoke(this, propertyChangedEventArgs2) //(Object sender, PropertyChangedEventArgs e)

		        INSN_18196A1F9:
		        ulong local31 = 0

		        this.ChannelState = local31
		        VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants = this._participants

		        _participants.Clear()
		        VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IChannelTextMessage> _messageLog = this._messageLog

		        _messageLog.Clear()
		        VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.ITranscribedMessage> _transcribedLog = this._transcribedLog

		        _transcribedLog.Clear()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void HandleSessionMessage(vx_evt_base_t eventMessage)
		ulong local2 = 0
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant24' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)
		vx_evt_message_t vx_evt_message_t = new vx_evt_message_t()
		ulong local15 = 0

		vx_evt_message_t..ctor({'constant24' (constant value of type System.IntPtr)}, local15) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String session_handle = vx_evt_message_t.session_handle
		System.String _sessionHandle = this._sessionHandle

		System.Boolean boolean2 = System.String.op_Inequality(session_handle, _sessionHandle) //(String a, String b)

		if (boolean2 == False)
		    VivoxUnity.Private.ChannelTextMessage channelTextMessage = new VivoxUnity.Private.ChannelTextMessage()

		    channelTextMessage..ctor()
		    VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants = this._participants

		    System.String participant_uri = vx_evt_message_t.participant_uri

		    System.Boolean boolean3 = _participants.ContainsKey(participant_uri) //(TK key)

		    if (boolean3 != False)
		        VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants2 = this._participants

		        System.String participant_uri2 = vx_evt_message_t.participant_uri

		        VivoxUnity.IParticipant item = _participants2.Item
		    else

		        System.String participant_uri3 = vx_evt_message_t.participant_uri

		        System.String participant_displayname = vx_evt_message_t.participant_displayname
		        VivoxUnity.AccountId accountId = new VivoxUnity.AccountId()

		        accountId..ctor(participant_uri3, participant_displayname) //(String uri, String displayname)
		    endif
            
		    channelTextMessage.<Sender>k__BackingField = accountId

		    System.String message_body = vx_evt_message_t.message_body
		    channelTextMessage.<Message>k__BackingField = message_body
		    ulong local39 = 0

		    System.DateTime now = System.DateTime.Now
		    channelTextMessage.<ReceivedTime>k__BackingField = now
		    System.Int32 _nextTextId = this._nextTextId
		    _nextTextId += 1
		    this._nextTextId = _nextTextId

		    System.String string = .ToString("D8") //(String format)
		    channelTextMessage.<Key>k__BackingField = string

		    System.String application_stanza_body = vx_evt_message_t.application_stanza_body
		    channelTextMessage.<ApplicationStanzaBody>k__BackingField = application_stanza_body

		    System.String application_stanza_namespace = vx_evt_message_t.application_stanza_namespace
		    channelTextMessage.<ApplicationStanzaNamespace>k__BackingField = application_stanza_namespace

		    System.String language = vx_evt_message_t.language
		    channelTextMessage.<Language>k__BackingField = language
		    channelTextMessage.<ChannelSession>k__BackingField = this

		    System.Int32 is_current_user = vx_evt_message_t.is_current_user
		    System.Boolean local52 = is_current_user != 0
		    channelTextMessage.<FromSelf>k__BackingField = local52
		    VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.IChannelTextMessage> _messageLog = this._messageLog

		    _messageLog.Enqueue(channelTextMessage) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void HandleSessionArchiveMessage(vx_evt_base_t eventMessage)
		ulong local2 = 0
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant24' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)
		vx_evt_session_archive_message_t vx_evt_session_archive_message_t = new vx_evt_session_archive_message_t()
		ulong local15 = 0

		vx_evt_session_archive_message_t..ctor({'constant24' (constant value of type System.IntPtr)}, local15) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String session_handle = vx_evt_session_archive_message_t.session_handle
		System.String _sessionHandle = this._sessionHandle

		System.Boolean boolean2 = System.String.op_Inequality(session_handle, _sessionHandle) //(String a, String b)

		if (boolean2 == False)

		    System.String time_stamp = vx_evt_session_archive_message_t.time_stamp

		    System.Boolean boolean3 = System.DateTime.TryParse(time_stamp, local2) //(String s, DateTime& result)

		    if (boolean3 == False)
                goto INSN_181969856
            endif
		    VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants = this._participants

		    System.String participant_uri = vx_evt_session_archive_message_t.participant_uri

		    VivoxUnity.IParticipant item = _participants.Item

		    if (item != 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local29 = 0
		    endif
            
		    VivoxUnity.Private.SessionArchiveMessage sessionArchiveMessage = new VivoxUnity.Private.SessionArchiveMessage()

		    sessionArchiveMessage..ctor()
		    sessionArchiveMessage.<ChannelSession>k__BackingField = this

		    System.String message_id = vx_evt_session_archive_message_t.message_id
		    sessionArchiveMessage.<Key>k__BackingField = message_id

		    System.String message_id2 = vx_evt_session_archive_message_t.message_id
		    sessionArchiveMessage.<MessageId>k__BackingField = message_id2

		    System.String query_id = vx_evt_session_archive_message_t.query_id
		    sessionArchiveMessage.<QueryId>k__BackingField = query_id
		    sessionArchiveMessage.<ReceivedTime>k__BackingField = local2

		    if (local2 == 0)
                goto INSN_1819697A2
            endif
		      = local2.

		    INSN_1819697A2:

		    System.String participant_uri2 = vx_evt_session_archive_message_t.participant_uri
		    VivoxUnity.AccountId accountId = new VivoxUnity.AccountId()
		    ulong local42 = 0

		    accountId..ctor(participant_uri2, local42) //(String uri, String displayname)
		    sessionArchiveMessage.<Sender>k__BackingField = accountId

		    System.String message_body = vx_evt_session_archive_message_t.message_body
		    sessionArchiveMessage.<Message>k__BackingField = message_body

		    System.Int32 is_current_user = vx_evt_session_archive_message_t.is_current_user
		    System.Boolean local47 = is_current_user != 0
		    sessionArchiveMessage.<FromSelf>k__BackingField = local47

		    System.String language = vx_evt_session_archive_message_t.language
		    sessionArchiveMessage.<Language>k__BackingField = language
		    VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.ISessionArchiveMessage> _sessionArchive = this._sessionArchive

		    _sessionArchive.Enqueue(sessionArchiveMessage) //(T item)
		endif
        
		return

		INSN_181969856:
		ulong local51 = 0

		VivoxUnity.VivoxDebug instance = VivoxUnity.VivoxDebug.Instance

		System.Type type = base.GetType()

		System.String name = type.Name

		System.Type type2 = eventMessage.GetType()

		System.String name2 = type2.Name

		System.String string = System.String.Concat(name, ": ", name2, " invalid message: Bad time format") //(String str0, String str1, String str2, String str3)
		ulong local60 = 0

		instance.DebugMessage(string, local60) //(Object message, vx_log_level severity)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void HandleSessionArchiveQueryEnd(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local12 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant21' (constant value of type System.IntPtr)}, local12) //(IntPtr value1, IntPtr value2)
		vx_evt_session_archive_query_end_t vx_evt_session_archive_query_end_t = new vx_evt_session_archive_query_end_t()
		ulong local16 = 0

		vx_evt_session_archive_query_end_t..ctor({'constant21' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String session_handle = vx_evt_session_archive_query_end_t.session_handle
		System.String _sessionHandle = this._sessionHandle

		System.Boolean boolean2 = System.String.op_Inequality(session_handle, _sessionHandle) //(String a, String b)

		if (boolean2 == False)
		    VivoxUnity.Private.ArchiveQueryResult _sessionArchiveResult = this._sessionArchiveResult
		    System.String QueryId = _sessionArchiveResult.<QueryId>k__BackingField

		    System.String query_id = vx_evt_session_archive_query_end_t.query_id

		    System.Boolean boolean3 = System.String.op_Inequality(QueryId, query_id) //(String a, String b)

		    if (boolean3 == False)
		        VivoxUnity.Private.ArchiveQueryResult _sessionArchiveResult2 = this._sessionArchiveResult

		        if (_sessionArchiveResult2.<Running>k__BackingField != False)
		            VivoxUnity.Private.ArchiveQueryResult archiveQueryResult = new VivoxUnity.Private.ArchiveQueryResult()

		            archiveQueryResult..ctor()

		            System.String query_id2 = vx_evt_session_archive_query_end_t.query_id
		            archiveQueryResult.<QueryId>k__BackingField = query_id2

		            System.Int32 return_code = vx_evt_session_archive_query_end_t.return_code
		            archiveQueryResult.<ReturnCode>k__BackingField = return_code

		            System.Int32 status_code = vx_evt_session_archive_query_end_t.status_code
		            archiveQueryResult.<StatusCode>k__BackingField = status_code

		            System.String first_id = vx_evt_session_archive_query_end_t.first_id
		            archiveQueryResult.<FirstId>k__BackingField = first_id

		            System.String last_id = vx_evt_session_archive_query_end_t.last_id
		            archiveQueryResult.<LastId>k__BackingField = last_id

		            System.UInt32 first_index = vx_evt_session_archive_query_end_t.first_index
		            archiveQueryResult.<FirstIndex>k__BackingField = first_index

		            System.UInt32 count = vx_evt_session_archive_query_end_t.count
		            archiveQueryResult.<TotalCount>k__BackingField = count
		            archiveQueryResult.<Running>k__BackingField = False
		            this._sessionArchiveResult = archiveQueryResult
		            System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		            if (propertyChanged != 0)
		                System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		                propertyChangedEventArgs..ctor("SessionArchiveResult") //(String propertyName)

		                propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void HandleSessionTranscribedMessage(vx_evt_base_t eventMessage)
		ulong local2 = 0
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant23' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)
		vx_evt_transcribed_message_t vx_evt_transcribed_message_t = new vx_evt_transcribed_message_t()
		ulong local15 = 0

		vx_evt_transcribed_message_t..ctor({'constant23' (constant value of type System.IntPtr)}, local15) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.String session_handle = vx_evt_transcribed_message_t.session_handle
		System.String _sessionHandle = this._sessionHandle

		System.Boolean boolean2 = System.String.op_Inequality(session_handle, _sessionHandle) //(String a, String b)

		if (boolean2 == False)
		    VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants = this._participants

		    System.String participant_uri = vx_evt_transcribed_message_t.participant_uri

		    System.Boolean boolean3 = _participants.ContainsKey(participant_uri) //(TK key)

		    if (boolean3 != False)
		        VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants2 = this._participants

		        System.String participant_uri2 = vx_evt_transcribed_message_t.participant_uri

		        VivoxUnity.IParticipant item = _participants2.Item
		    else

		        System.String participant_uri3 = vx_evt_transcribed_message_t.participant_uri

		        System.String participant_displayname = vx_evt_transcribed_message_t.participant_displayname
		        VivoxUnity.AccountId accountId = new VivoxUnity.AccountId()

		        accountId..ctor(participant_uri3, participant_displayname) //(String uri, String displayname)
		    endif
            

		    System.String text = vx_evt_transcribed_message_t.text
		    System.Int32 _nextTranscriptiontId = this._nextTranscriptiontId
		    _nextTranscriptiontId += 1
		    this._nextTranscriptiontId = _nextTranscriptiontId

		    System.String string = .ToString("D8") //(String format)

		    System.String language = vx_evt_transcribed_message_t.language

		    System.Int32 is_current_user = vx_evt_transcribed_message_t.is_current_user
		    VivoxUnity.Private.TranscribedMessage transcribedMessage = new VivoxUnity.Private.TranscribedMessage()

		    transcribedMessage..ctor()
		    ulong local46 = 0

		    System.DateTime now = System.DateTime.Now
		    transcribedMessage.<ReceivedTime>k__BackingField = now
		    transcribedMessage.<Sender>k__BackingField = accountId
		    transcribedMessage.<Message>k__BackingField = text
		    transcribedMessage.<Key>k__BackingField = string
		    transcribedMessage.<Language>k__BackingField = language
		    transcribedMessage.<ChannelSession>k__BackingField = this
		    System.Boolean local48 = is_current_user != 0
		    transcribedMessage.<FromSelf>k__BackingField = local48
		    VivoxUnity.Common.ReadWriteQueue`1<VivoxUnity.ITranscribedMessage> _transcribedLog = this._transcribedLog

		    _transcribedLog.Enqueue(transcribedMessage) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.IAsyncResult BeginConnect(System.Boolean connectAudio, System.Boolean connectText, System.Boolean switchTransmission, System.String accessToken, System.AsyncCallback callback)
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass33_0 enumeratorInstance = new VivoxUnity.Private.ChannelSession/<>c__DisplayClass33_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		this.AssertSessionNotDeleted()

		[instruction error - managed method being called is null]

		if (enumeratorInstance == 0)

		    if (connectAudio == False)

		        if (connectText != False)
		        endif
                

		        if (this._audioState == 0)

		            if (this._textState == 0)
		                VivoxUnity.AsyncNoResult asyncNoResult = new VivoxUnity.AsyncNoResult()

		                asyncNoResult..ctor()
		                asyncNoResult.<Callback>k__BackingField = 0
		                asyncNoResult.<CompletedSynchronously>k__BackingField = False
		                enumeratorInstance.ar = asyncNoResult
		                vx_req_sessiongroup_add_session_t vx_req_sessiongroup_add_session_t = new vx_req_sessiongroup_add_session_t()

		                vx_req_sessiongroup_add_session_t..ctor()
		                VivoxUnity.Private.LoginSession _loginSession = this._loginSession
		                System.String _accountHandle = _loginSession._accountHandle

		                vx_req_sessiongroup_add_session_t.account_handle = _accountHandle
		                VivoxUnity.ChannelId Key = this.<Key>k__BackingField

		                System.String string = Key.ToString()

		                vx_req_sessiongroup_add_session_t.uri = string
		                System.String _sessionHandle = this._sessionHandle

		                vx_req_sessiongroup_add_session_t.session_handle = _sessionHandle
		                System.String GroupId = this.<GroupId>k__BackingField

		                vx_req_sessiongroup_add_session_t.sessiongroup_handle = GroupId

		                vx_req_sessiongroup_add_session_t.connect_audio = connectAudio
		                connectAudio = connectText

		                vx_req_sessiongroup_add_session_t.connect_text = connectAudio

		                vx_req_sessiongroup_add_session_t.set_access_token()
		                enumeratorInstance.request = vx_req_sessiongroup_add_session_t
		                ulong local27 = 0

		                VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		                vx_req_sessiongroup_add_session_t request = enumeratorInstance.request

		                vx_req_base_t vx_req_base_t = vx_req_sessiongroup_add_session_t.op_Implicit(request) //(vx_req_sessiongroup_add_session_t t)
		                System.AsyncCallback asyncCallback = new System.AsyncCallback()

		                asyncCallback..ctor(enumeratorInstance, {'<BeginConnect>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                System.IAsyncResult iAsyncResult = instance.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)

		                if (connectAudio != False)
		                    System.Int32 1 = 1

		                    this.AudioState = 1
		                endif
                        

		                if (connectText == False)
                            goto INSN_181967A39
                        endif
		                System.Int32 1 = 1

		                this.TextState = 1

		                INSN_181967A39:
		                System.Int32 1 = 1

		                this.ChannelState = 1

		                if ( != 0)
                            goto INSN_181967A61
                        endif
		                VivoxUnity.Private.LoginSession _loginSession2 = this._loginSession

		                _loginSession2.SetTransmission()

		                INSN_181967A61:

		                if (connectAudio != False)
                            goto INSN_181967A93
                        endif
		                ulong local41 = 0

		                VivoxUnity.VivoxDebug instance2 = VivoxUnity.VivoxDebug.Instance

		                instance2.DebugMessage("Switching audio transmission exclusively to text-only channel -- this is allowed but unusual.", 3) //(Object message, vx_log_level severity)

		                INSN_181967A93:
		                VivoxUnity.Private.LoginSession _loginSession3 = this._loginSession
		                VivoxUnity.ChannelId Key2 = this.<Key>k__BackingField
		                System.Int32 1 = 1

		                _loginSession3.SetTransmissionMode(1, Key2) //(TransmissionMode mode, ChannelId singleChannel)
		                VivoxUnity.AsyncNoResult asyncNoResult2 = enumeratorInstance.ar
		                return asyncNoResult2
		                throw new System.NullReferenceException()
		            endif
                    

		            System.Type type = base.GetType()
		            throw new System.NullReferenceException()

		            System.String string2 = System.String.Concat()
		            System.ArgumentException argumentException = new System.ArgumentException()

		            argumentException..ctor(string2, "connectAudio") //(String message, String paramName)
		        endif
                

		        System.Type type2 = base.GetType()
		        throw new System.NullReferenceException()

		        System.String string3 = System.String.Concat()
		        System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		        invalidOperationException..ctor(string3) //(String message)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void EndConnect(System.IAsyncResult ar)

		if (ar != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (ar != 0)

		        if ( == 0)
		        endif
                
		        return
		    endif
            



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.IAsyncResult Disconnect(System.AsyncCallback callback)
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass35_0 enumeratorInstance = new VivoxUnity.Private.ChannelSession/<>c__DisplayClass35_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		this.AssertSessionNotDeleted()
		VivoxUnity.AsyncNoResult asyncNoResult = new VivoxUnity.AsyncNoResult()

		asyncNoResult..ctor()
		asyncNoResult.<Callback>k__BackingField = callback
		asyncNoResult.<CompletedSynchronously>k__BackingField = False
		enumeratorInstance.ar = asyncNoResult
		VivoxUnity.ConnectionState _audioState = this._audioState

		if (_audioState > 1)
		    VivoxUnity.ConnectionState _textState = this._textState

		    if (_textState > 1)
                goto INSN_18196856B
            endif
		endif
        
		vx_req_sessiongroup_remove_session_t vx_req_sessiongroup_remove_session_t = new vx_req_sessiongroup_remove_session_t()

		vx_req_sessiongroup_remove_session_t..ctor()
		System.String _sessionHandle = this._sessionHandle

		vx_req_sessiongroup_remove_session_t.session_handle = _sessionHandle
		System.String GroupId = this.<GroupId>k__BackingField

		vx_req_sessiongroup_remove_session_t.sessiongroup_handle = GroupId
		enumeratorInstance.request = vx_req_sessiongroup_remove_session_t
		ulong local15 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		vx_req_sessiongroup_remove_session_t request = enumeratorInstance.request

		vx_req_base_t vx_req_base_t = vx_req_sessiongroup_remove_session_t.op_Implicit(request) //(vx_req_sessiongroup_remove_session_t t)
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(enumeratorInstance, {'<Disconnect>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.IAsyncResult iAsyncResult = instance.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)
		VivoxUnity.ConnectionState _audioState2 = this._audioState

		if (_audioState2 == 0)
            goto INSN_181968479
        endif
		VivoxUnity.ConnectionState _audioState3 = this._audioState

		if (_audioState3 == 3)
            goto INSN_181968479
        endif
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		this._audioState = 3

		if (propertyChanged == 0)
            goto INSN_181968479
        endif
		System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		propertyChangedEventArgs..ctor("AudioState") //(String propertyName)

		propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)

		INSN_181968479:
		VivoxUnity.ConnectionState _textState2 = this._textState

		if (_textState2 == 0)
            goto INSN_1819684F2
        endif
		VivoxUnity.ConnectionState _textState3 = this._textState

		if (_textState3 == 3)
            goto INSN_1819684F2
        endif
		System.ComponentModel.PropertyChangedEventHandler propertyChanged2 = this.PropertyChanged
		this._textState = 3

		if (propertyChanged2 == 0)
            goto INSN_1819684F2
        endif
		System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs2 = new System.ComponentModel.PropertyChangedEventArgs()

		propertyChangedEventArgs2..ctor("TextState") //(String propertyName)

		propertyChanged2.Invoke(this, propertyChangedEventArgs2) //(Object sender, PropertyChangedEventArgs e)

		INSN_1819684F2:
		VivoxUnity.ConnectionState _channelState = this._channelState

		if (_channelState == 0)
            goto INSN_18196856B
        endif
		VivoxUnity.ConnectionState _channelState2 = this._channelState

		if (_channelState2 == 3)
            goto INSN_18196856B
        endif
		System.ComponentModel.PropertyChangedEventHandler propertyChanged3 = this.PropertyChanged
		this._channelState = 3

		if (propertyChanged3 == 0)
            goto INSN_18196856B
        endif
		System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs3 = new System.ComponentModel.PropertyChangedEventArgs()

		propertyChangedEventArgs3..ctor("ChannelState") //(String propertyName)

		propertyChanged3.Invoke(this, propertyChangedEventArgs3) //(Object sender, PropertyChangedEventArgs e)

		INSN_18196856B:
		return propertyChangedEventArgs3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.IAsyncResult BeginSetAudioConnected(System.Boolean value, System.Boolean switchTransmission, System.AsyncCallback callback)
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_0 enumeratorInstance = new VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_0()

		enumeratorInstance..ctor()

		this.AssertSessionNotDeleted()
		VivoxUnity.AsyncNoResult asyncNoResult = new VivoxUnity.AsyncNoResult()

		asyncNoResult..ctor()
		asyncNoResult.<Callback>k__BackingField = callback
		asyncNoResult.<CompletedSynchronously>k__BackingField = False
		enumeratorInstance.ar = asyncNoResult

		if (switchTransmission != value)
		    VivoxUnity.Private.LoginSession _loginSession = this._loginSession
		    VivoxUnity.ChannelId Key = this.<Key>k__BackingField
		    System.Int32 1 = 1

		    _loginSession.SetTransmissionMode(1, Key) //(TransmissionMode mode, ChannelId singleChannel)
		endif
        
		VivoxUnity.ConnectionState _audioState = this._audioState

		if (value != False)
            goto INSN_181967D71
        endif

		if (_audioState == 0)
            goto INSN_181967FA5
        endif

		INSN_181967D71:

		if (_audioState == 2)
            goto INSN_181967FA5
        endif
		System.Boolean local13 = _audioState == 1

		if (local13 != False)
            goto INSN_181967FA5
        endif

		if (value != False)
            goto INSN_181967EA9
        endif
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_2 enumeratorInstance2 = new VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_2()

		enumeratorInstance2..ctor()
		enumeratorInstance2.CS$<>8__locals2 = enumeratorInstance
		VivoxUnity.Private.LoginSession _loginSession2 = this._loginSession
		VivoxUnity.ChannelId _transmittingChannel = _loginSession2._transmittingChannel

		if (_transmittingChannel == 0)
            goto INSN_181967E07
        endif

		[instruction error - managed method being called is null]
		ulong local19 = 0

		if (constant31 == 0)
            goto INSN_181967E03
        endif
		_loginSession2._transmittingChannel = local19

		INSN_181967E03:
		_loginSession2._transmissionType = local19

		INSN_181967E07:
		vx_req_session_media_disconnect_t vx_req_session_media_disconnect_t = new vx_req_session_media_disconnect_t()

		vx_req_session_media_disconnect_t..ctor()
		enumeratorInstance2.request = vx_req_session_media_disconnect_t
		vx_req_session_media_disconnect_t request = enumeratorInstance2.request
		System.String _sessionHandle = this._sessionHandle

		request.session_handle = _sessionHandle
		ulong local26 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		vx_req_session_media_disconnect_t request2 = enumeratorInstance2.request

		vx_req_base_t vx_req_base_t = vx_req_session_media_disconnect_t.op_Implicit(request2) //(vx_req_session_media_disconnect_t t)
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(enumeratorInstance2, {'<BeginSetAudioConnected>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.IAsyncResult iAsyncResult = instance.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)

		INSN_181967EA9:
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_1 enumeratorInstance3 = new VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_1()

		enumeratorInstance3..ctor()
		enumeratorInstance3.CS$<>8__locals1 = asyncCallback
		vx_req_session_media_connect_t vx_req_session_media_connect_t = new vx_req_session_media_connect_t()

		vx_req_session_media_connect_t..ctor()
		enumeratorInstance3.request = vx_req_session_media_connect_t
		vx_req_session_media_connect_t request3 = enumeratorInstance3.request
		System.String _sessionHandle2 = this._sessionHandle

		request3.session_handle = _sessionHandle2
		ulong local42 = 0

		VivoxUnity.VxClient instance2 = VivoxUnity.VxClient.Instance
		vx_req_session_media_connect_t request4 = enumeratorInstance3.request

		vx_req_base_t vx_req_base_t2 = vx_req_session_media_connect_t.op_Implicit(request4) //(vx_req_session_media_connect_t t)
		System.AsyncCallback asyncCallback2 = new System.AsyncCallback()

		asyncCallback2..ctor(enumeratorInstance3, {'<BeginSetAudioConnected>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.IAsyncResult iAsyncResult2 = instance2.BeginIssueRequest(vx_req_base_t2, asyncCallback2) //(vx_req_base_t request, AsyncCallback callback)

		this.AudioState = 1
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_0 cS$<>8__locals1 = enumeratorInstance3.CS$<>8__locals1
		VivoxUnity.AsyncNoResult asyncNoResult2 = cS$<>8__locals1.ar
		return asyncNoResult2

		INSN_181967FA5:
		asyncNoResult2.<CompletedSynchronously>k__BackingField = True

		this.SetComplete()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void EndSetAudioConnected(System.IAsyncResult result)

		this.AssertSessionNotDeleted()

		if (result != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0

		    if (result != 0)

		        if ( == 0)
		        endif
                
		        return
		    endif
            



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.String get_SessionHandle()
		System.String _sessionHandle = this._sessionHandle
		return _sessionHandle



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.String get_GroupId()
		System.String GroupId = this.<GroupId>k__BackingField
		return GroupId



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	VivoxUnity.ChannelId get_Key()
		VivoxUnity.ChannelId Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	VivoxUnity.ConnectionState get_AudioState()
		VivoxUnity.ConnectionState _audioState = this._audioState
		return _audioState



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void set_AudioState(VivoxUnity.ConnectionState value)
		System.Int32 local2 = value.value__

		if (local2 != this._audioState)
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		    this._audioState = local2

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("AudioState") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            

		    if (local2 != 2)
                goto INSN_18196B8ED
            endif

		    this.CheckSessionConnection()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	VivoxUnity.ConnectionState get_TextState()
		VivoxUnity.ConnectionState _textState = this._textState
		return _textState



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void set_TextState(VivoxUnity.ConnectionState value)
		System.Int32 local2 = value.value__

		if (local2 != this._textState)
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		    this._textState = local2

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("TextState") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            

		    if (local2 != 2)
                goto INSN_18196BA2D
            endif

		    this.CheckSessionConnection()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	VivoxUnity.ConnectionState get_ChannelState()
		VivoxUnity.ConnectionState _channelState = this._channelState
		return _channelState



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void set_ChannelState(VivoxUnity.ConnectionState value)
		System.Int32 local2 = value.value__

		if (local2 != this._channelState)
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		    this._channelState = local2

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("ChannelState") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	VivoxUnity.IReadOnlyDictionary`2<System.String,VivoxUnity.IParticipant> get_Participants()
		VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IParticipant,VivoxUnity.Private.ChannelParticipant> _participants = this._participants
		return _participants



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	VivoxUnity.ChannelId get_Channel()
		VivoxUnity.ChannelId Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void Set3DPosition(UnityEngine.Vector3 speakerPos, UnityEngine.Vector3 listenerPos, UnityEngine.Vector3 listenerAtOrient, UnityEngine.Vector3 listenerUpOrient)
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass86_0 enumeratorInstance = new VivoxUnity.Private.ChannelSession/<>c__DisplayClass86_0()

		enumeratorInstance..ctor()
		VivoxUnity.ChannelId Key = this.<Key>k__BackingField

		if (Key._type == 1)
		    ulong local8 = 0

		    VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance

		    if (instance._startCount > 0)
		        VivoxUnity.ConnectionState _audioState = this._audioState

		        if (_audioState == 2)

		            if (this._textState != -3)
		            endif
                    

		            if (this._textState == 2)

		                if (_audioState == 0)
		                endif
                        
		                vx_req_session_set_3d_position_t vx_req_session_set_3d_position_t = new vx_req_session_set_3d_position_t()

		                vx_req_session_set_3d_position_t..ctor()
		                enumeratorInstance.request = vx_req_session_set_3d_position_t
		                vx_req_session_set_3d_position_t request = enumeratorInstance.request
		                System.String _sessionHandle = this._sessionHandle
		                ulong local15 = 0

		                request.session_handle = _sessionHandle
		                System.Single[] local17 = new System.Single[3]
		                local17[0] = 
		                local17[0] = 
		                local17[1] = 
		                System.Single[] local19 = new System.Single[3]
		                local19[0] = 
		                local19[0] = 
		                local19[1] = 
		                System.Single[] local21 = new System.Single[3]
		                local21[0] = 
		                local21[0] = 
		                local21[1] = 
		                System.Single[] local23 = new System.Single[3]
		                  = local15.
		                local23[0] = 
		                local23[0] = 
		                local23[1] = 

		                local23.Set3DPosition(local17, local19, local21, local23) //(Single[] speakerPos, Single[] listenerPos, Single[] listenerAtOrient, Single[] listenerUpOrient)
		                ulong local25 = 0

		                VivoxUnity.VxClient instance2 = VivoxUnity.VxClient.Instance
		                vx_req_session_set_3d_position_t request2 = enumeratorInstance.request

		                vx_req_base_t vx_req_base_t = vx_req_session_set_3d_position_t.op_Implicit(request2) //(vx_req_session_set_3d_position_t t)
		                System.AsyncCallback asyncCallback = new System.AsyncCallback()

		                asyncCallback..ctor(enumeratorInstance, {'<Set3DPosition>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                System.IAsyncResult iAsyncResult = instance2.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession
	System.Void Delete()
		ulong local2 = 0

		System.IAsyncResult iAsyncResult = this.Disconnect(local2) //(AsyncCallback callback)
		ulong local4 = 0
		this._deleted = True

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		VivoxUnity.VxClient/HandleEventMessage handleEventMessage = new VivoxUnity.VxClient/HandleEventMessage()

		handleEventMessage..ctor(this, {'InstanceOnEventMessageReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		instance.remove_EventMessageReceived(handleEventMessage) //(HandleEventMessage value)
		VivoxUnity.Private.LoginSession _loginSession = this._loginSession
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor(this, {'InstanceOnLoginSessionPropertyChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = _loginSession.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, propertyChangedEventHandler) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18196824E
            endif
		endif
        

		if (delegate == propertyChanged)
		    return
		    throw new System.NullReferenceException()

		    INSN_18196824E:



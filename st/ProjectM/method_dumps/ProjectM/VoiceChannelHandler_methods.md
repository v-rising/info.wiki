Type: VoiceChannelHandler


	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	static System.Void add_VoiceChannelConnecting(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelConnecting = ProjectM.VoiceChannelHandler.VoiceChannelConnecting

		System.Delegate delegate = System.Delegate.Combine(voiceChannelConnecting, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A6C8E9
            endif
		endif
        

		if (VoiceChannelHandler == voiceChannelConnecting)
		    return

		    INSN_184A6C8E9:



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	static System.Void remove_VoiceChannelConnecting(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelConnecting = ProjectM.VoiceChannelHandler.VoiceChannelConnecting

		System.Delegate delegate = System.Delegate.Remove(voiceChannelConnecting, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A6CBE9
            endif
		endif
        

		if (VoiceChannelHandler == voiceChannelConnecting)
		    return

		    INSN_184A6CBE9:



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	static System.Void add_VoiceChannelConnected(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelConnected = ProjectM.VoiceChannelHandler.VoiceChannelConnected

		System.Delegate delegate = System.Delegate.Combine(voiceChannelConnected, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A6C82D
            endif
		endif
        
		 += 8

		if (VoiceChannelHandler == voiceChannelConnected)
		    return

		    INSN_184A6C82D:



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	static System.Void remove_VoiceChannelConnected(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelConnected = ProjectM.VoiceChannelHandler.VoiceChannelConnected

		System.Delegate delegate = System.Delegate.Remove(voiceChannelConnected, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A6CB2D
            endif
		endif
        
		 += 8

		if (VoiceChannelHandler == voiceChannelConnected)
		    return

		    INSN_184A6CB2D:



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	static System.Void add_VoiceChannelDisconnecting(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelDisconnecting = ProjectM.VoiceChannelHandler.VoiceChannelDisconnecting

		System.Delegate delegate = System.Delegate.Combine(voiceChannelDisconnecting, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A6CA6D
            endif
		endif
        
		 += 16

		if (VoiceChannelHandler == voiceChannelDisconnecting)
		    return

		    INSN_184A6CA6D:



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	static System.Void remove_VoiceChannelDisconnecting(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelDisconnecting = ProjectM.VoiceChannelHandler.VoiceChannelDisconnecting

		System.Delegate delegate = System.Delegate.Remove(voiceChannelDisconnecting, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A6CD6D
            endif
		endif
        
		 += 16

		if (VoiceChannelHandler == voiceChannelDisconnecting)
		    return

		    INSN_184A6CD6D:



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	static System.Void add_VoiceChannelDisconnected(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelDisconnected = ProjectM.VoiceChannelHandler.VoiceChannelDisconnected

		System.Delegate delegate = System.Delegate.Combine(voiceChannelDisconnected, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A6C9AD
            endif
		endif
        
		 += 24

		if (VoiceChannelHandler == voiceChannelDisconnected)
		    return

		    INSN_184A6C9AD:



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	static System.Void remove_VoiceChannelDisconnected(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelDisconnected = ProjectM.VoiceChannelHandler.VoiceChannelDisconnected

		System.Delegate delegate = System.Delegate.Remove(voiceChannelDisconnected, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_184A6CCAD
            endif
		endif
        
		 += 24

		if (VoiceChannelHandler == voiceChannelDisconnected)
		    return

		    INSN_184A6CCAD:



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	System.Void Subscribe(VivoxUnity.IChannelSession channelSession)
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor(this, {'OnChannelAudioPropertyChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	System.Void Unsubscribe(VivoxUnity.IChannelSession channelSession)
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor(this, {'OnChannelAudioPropertyChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	System.Void OnAudioChannelConnecting(VivoxUnity.IChannelSession channelSession)

		if (channelSession != 0)
		    System.Action`1<VivoxUnity.IChannelSession> voiceChannelConnecting = ProjectM.VoiceChannelHandler.VoiceChannelConnecting

		    if (voiceChannelConnecting != 0)

		        voiceChannelConnecting.Invoke(channelSession) //(T obj)
		        return
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	System.Void OnAudioChannelConnected(VivoxUnity.IChannelSession channelSession)

		if (channelSession != 0)
		    System.Action`1<VivoxUnity.IChannelSession> voiceChannelConnected = ProjectM.VoiceChannelHandler.VoiceChannelConnected

		    if (voiceChannelConnected != 0)

		        voiceChannelConnected.Invoke(channelSession) //(T obj)
		        return
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	System.Void OnAudioChannelDisconnecting(VivoxUnity.IChannelSession channelSession)

		if (channelSession != 0)
		    System.Action`1<VivoxUnity.IChannelSession> voiceChannelDisconnecting = ProjectM.VoiceChannelHandler.VoiceChannelDisconnecting

		    if (voiceChannelDisconnecting != 0)

		        voiceChannelDisconnecting.Invoke(channelSession) //(T obj)
		        return
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	System.Void OnAudioChannelDisconnected(VivoxUnity.IChannelSession channelSession)

		if (channelSession != 0)
		    System.Action`1<VivoxUnity.IChannelSession> voiceChannelDisconnected = ProjectM.VoiceChannelHandler.VoiceChannelDisconnected

		    if (voiceChannelDisconnected != 0)

		        voiceChannelDisconnected.Invoke(channelSession) //(T obj)
		    endif
            

		    this.Unsubscribe(channelSession) //(IChannelSession channelSession)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	System.Void ToggleAudioChannelActive(VivoxUnity.IChannelSession channelSession, System.Boolean join)
		ProjectM.VoiceChannelHandler/<>c__DisplayClass18_0 enumeratorInstance = new ProjectM.VoiceChannelHandler/<>c__DisplayClass18_0()

		enumeratorInstance..ctor()
		enumeratorInstance.channelSession = channelSession
		enumeratorInstance.<>4__this = this

		if (join != False)
		    VivoxUnity.IChannelSession channelSession = enumeratorInstance.channelSession

		    this.Subscribe(channelSession) //(IChannelSession channelSession)
		endif
        
		VivoxUnity.IChannelSession channelSession2 = enumeratorInstance.channelSession
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(enumeratorInstance, {'<ToggleAudioChannelActive>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		if (join != False)
            goto INSN_184A6C6B9
        endif
		VivoxUnity.IChannelSession channelSession3 = enumeratorInstance.channelSession

		this.Unsubscribe(channelSession3) //(IChannelSession channelSession)

		INSN_184A6C6B9:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	System.Void OnChannelAudioPropertyChanged(System.Object sender, System.ComponentModel.PropertyChangedEventArgs propArgs)

		if (sender == 0)
		else

		    if ("AudioState" == 0)
                goto INSN_184A6C4E3
            endif
		endif
        

		System.String propertyName = propArgs.PropertyName

		[instruction error - managed method being called is null]

		if (propertyName == 0)
            goto INSN_184A6C459
        endif

		if (propertyName == 0)
            goto INSN_184A6C474
        endif

		if (propertyName == 0)
            goto INSN_184A6C40C
        endif

		if (propertyName == 0)
            goto INSN_184A6C3D0
        endif

		if (propertyName != 1)
            goto INSN_184A6C459
        endif
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelDisconnecting = ProjectM.VoiceChannelHandler.VoiceChannelDisconnecting

		INSN_184A6C3D0:
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelConnected = ProjectM.VoiceChannelHandler.VoiceChannelConnected

		INSN_184A6C40C:
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelConnecting = ProjectM.VoiceChannelHandler.VoiceChannelConnecting

		if (voiceChannelConnecting == 0)
            goto INSN_184A6C459
        endif

		voiceChannelConnecting.Invoke()

		INSN_184A6C459:
		return

		INSN_184A6C474:

		.Unsubscribe()
		System.Action`1<VivoxUnity.IChannelSession> voiceChannelDisconnected = ProjectM.VoiceChannelHandler.VoiceChannelDisconnected

		if (voiceChannelDisconnected == 0)
            goto INSN_184A6C4D0
        endif

		voiceChannelDisconnected.Invoke()

		INSN_184A6C4D0:

		.Unsubscribe()

		INSN_184A6C4E3:



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceChannelHandler
	System.Void .ctor()

		base..ctor()
		return



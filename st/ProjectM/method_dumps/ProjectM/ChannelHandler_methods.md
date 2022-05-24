Type: ChannelHandler


	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void add_ChannelConnecting(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelConnecting = ProjectM.ChannelHandler.ChannelConnecting

		System.Delegate delegate = System.Delegate.Combine(channelConnecting, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1849B0D29
            endif
		endif
        

		if (ChannelHandler == channelConnecting)
		    return

		    INSN_1849B0D29:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void remove_ChannelConnecting(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelConnecting = ProjectM.ChannelHandler.ChannelConnecting

		System.Delegate delegate = System.Delegate.Remove(channelConnecting, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1849B1029
            endif
		endif
        

		if (ChannelHandler == channelConnecting)
		    return

		    INSN_1849B1029:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void add_ChannelConnected(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelConnected = ProjectM.ChannelHandler.ChannelConnected

		System.Delegate delegate = System.Delegate.Combine(channelConnected, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1849B0C6D
            endif
		endif
        
		 += 8

		if (ChannelHandler == channelConnected)
		    return

		    INSN_1849B0C6D:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void remove_ChannelConnected(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelConnected = ProjectM.ChannelHandler.ChannelConnected

		System.Delegate delegate = System.Delegate.Remove(channelConnected, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1849B0F6D
            endif
		endif
        
		 += 8

		if (ChannelHandler == channelConnected)
		    return

		    INSN_1849B0F6D:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void add_ChannelDisconnecting(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnecting = ProjectM.ChannelHandler.ChannelDisconnecting

		System.Delegate delegate = System.Delegate.Combine(channelDisconnecting, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1849B0EAD
            endif
		endif
        
		 += 16

		if (ChannelHandler == channelDisconnecting)
		    return

		    INSN_1849B0EAD:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void remove_ChannelDisconnecting(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnecting = ProjectM.ChannelHandler.ChannelDisconnecting

		System.Delegate delegate = System.Delegate.Remove(channelDisconnecting, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1849B11AD
            endif
		endif
        
		 += 16

		if (ChannelHandler == channelDisconnecting)
		    return

		    INSN_1849B11AD:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void add_ChannelDisconnected(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnected = ProjectM.ChannelHandler.ChannelDisconnected

		System.Delegate delegate = System.Delegate.Combine(channelDisconnected, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1849B0DED
            endif
		endif
        
		 += 24

		if (ChannelHandler == channelDisconnected)
		    return

		    INSN_1849B0DED:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void remove_ChannelDisconnected(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnected = ProjectM.ChannelHandler.ChannelDisconnected

		System.Delegate delegate = System.Delegate.Remove(channelDisconnected, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1849B10ED
            endif
		endif
        
		 += 24

		if (ChannelHandler == channelDisconnected)
		    return

		    INSN_1849B10ED:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	System.Void Subscribe(VivoxUnity.IChannelSession channelSession)
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor(this, {'OnChannelStatePropertyChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	System.Void Unsubscribe(VivoxUnity.IChannelSession channelSession)
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor(this, {'OnChannelStatePropertyChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	System.Void OnChannelConnecting(VivoxUnity.IChannelSession channelSession)
		System.Action`1<VivoxUnity.IChannelSession> channelConnecting = ProjectM.ChannelHandler.ChannelConnecting

		if (channelConnecting != 0)

		    channelConnecting.Invoke(channelSession) //(T obj)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	System.Void OnChannelConnected(VivoxUnity.IChannelSession channelSession)
		System.Action`1<VivoxUnity.IChannelSession> channelConnected = ProjectM.ChannelHandler.ChannelConnected

		if (channelConnected != 0)

		    channelConnected.Invoke(channelSession) //(T obj)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	System.Void OnChannelDisconnecting(VivoxUnity.IChannelSession channelSession)
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnecting = ProjectM.ChannelHandler.ChannelDisconnecting

		if (channelDisconnecting != 0)

		    channelDisconnecting.Invoke(channelSession) //(T obj)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	System.Void OnChannelDisconnected(VivoxUnity.IChannelSession channelSession)
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnected = ProjectM.ChannelHandler.ChannelDisconnected

		if (channelDisconnected != 0)

		    channelDisconnected.Invoke(channelSession) //(T obj)
		endif
        
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor(this, {'OnChannelStatePropertyChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	System.Void OnChannelStatePropertyChanged(System.Object sender, System.ComponentModel.PropertyChangedEventArgs channelArgs)

		if (sender == 0)
		else

		    if ("ChannelState" == 0)
                goto INSN_1849B0A66
            endif
		endif
        

		System.String propertyName = channelArgs.PropertyName

		[instruction error - managed method being called is null]

		if (propertyName == 0)
            goto INSN_1849B0989
        endif

		if (propertyName == 0)
            goto INSN_1849B09A4
        endif

		if (propertyName == 0)
            goto INSN_1849B093C
        endif

		if (propertyName == 0)
            goto INSN_1849B0900
        endif

		if (propertyName != 1)
            goto INSN_1849B0989
        endif
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnecting = ProjectM.ChannelHandler.ChannelDisconnecting

		INSN_1849B0900:
		System.Action`1<VivoxUnity.IChannelSession> channelConnected = ProjectM.ChannelHandler.ChannelConnected

		INSN_1849B093C:
		System.Action`1<VivoxUnity.IChannelSession> channelConnecting = ProjectM.ChannelHandler.ChannelConnecting

		if (channelConnecting == 0)
            goto INSN_1849B0989
        endif

		channelConnecting.Invoke()

		INSN_1849B0989:
		return

		INSN_1849B09A4:
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnected = ProjectM.ChannelHandler.ChannelDisconnected

		if (channelDisconnected == 0)
            goto INSN_1849B09F2
        endif

		channelDisconnected.Invoke()

		INSN_1849B09F2:
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor()

		INSN_1849B0A66:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	System.Void .ctor()

		base..ctor()
		return



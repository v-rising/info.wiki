Type: ChannelHandler


	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void add_ChannelConnecting(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelConnecting = ProjectM.ChannelHandler.ChannelConnecting

		System.Delegate delegate = System.Delegate.Combine(channelConnecting, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1823E1999
            endif
		endif
        

		if (ChannelHandler == channelConnecting)
		    return

		    INSN_1823E1999:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void remove_ChannelConnecting(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelConnecting = ProjectM.ChannelHandler.ChannelConnecting

		System.Delegate delegate = System.Delegate.Remove(channelConnecting, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1823E1C99
            endif
		endif
        

		if (ChannelHandler == channelConnecting)
		    return

		    INSN_1823E1C99:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void add_ChannelConnected(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelConnected = ProjectM.ChannelHandler.ChannelConnected

		System.Delegate delegate = System.Delegate.Combine(channelConnected, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1823E18DD
            endif
		endif
        
		 += 8

		if (ChannelHandler == channelConnected)
		    return

		    INSN_1823E18DD:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void remove_ChannelConnected(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelConnected = ProjectM.ChannelHandler.ChannelConnected

		System.Delegate delegate = System.Delegate.Remove(channelConnected, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1823E1BDD
            endif
		endif
        
		 += 8

		if (ChannelHandler == channelConnected)
		    return

		    INSN_1823E1BDD:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void add_ChannelDisconnecting(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnecting = ProjectM.ChannelHandler.ChannelDisconnecting

		System.Delegate delegate = System.Delegate.Combine(channelDisconnecting, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1823E1B1D
            endif
		endif
        
		 += 16

		if (ChannelHandler == channelDisconnecting)
		    return

		    INSN_1823E1B1D:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void remove_ChannelDisconnecting(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnecting = ProjectM.ChannelHandler.ChannelDisconnecting

		System.Delegate delegate = System.Delegate.Remove(channelDisconnecting, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1823E1E1D
            endif
		endif
        
		 += 16

		if (ChannelHandler == channelDisconnecting)
		    return

		    INSN_1823E1E1D:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void add_ChannelDisconnected(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnected = ProjectM.ChannelHandler.ChannelDisconnected

		System.Delegate delegate = System.Delegate.Combine(channelDisconnected, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1823E1A5D
            endif
		endif
        
		 += 24

		if (ChannelHandler == channelDisconnected)
		    return

		    INSN_1823E1A5D:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	static System.Void remove_ChannelDisconnected(System.Action`1<VivoxUnity.IChannelSession> value)
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnected = ProjectM.ChannelHandler.ChannelDisconnected

		System.Delegate delegate = System.Delegate.Remove(channelDisconnected, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1823E1D5D
            endif
		endif
        
		 += 24

		if (ChannelHandler == channelDisconnected)
		    return

		    INSN_1823E1D5D:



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
                goto INSN_1823E16D6
            endif
		endif
        

		System.String propertyName = channelArgs.PropertyName

		[instruction error - managed method being called is null]

		if (propertyName == 0)
            goto INSN_1823E15F9
        endif

		if (propertyName == 0)
            goto INSN_1823E1614
        endif

		if (propertyName == 0)
            goto INSN_1823E15AC
        endif

		if (propertyName == 0)
            goto INSN_1823E1570
        endif

		if (propertyName != 1)
            goto INSN_1823E15F9
        endif
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnecting = ProjectM.ChannelHandler.ChannelDisconnecting

		INSN_1823E1570:
		System.Action`1<VivoxUnity.IChannelSession> channelConnected = ProjectM.ChannelHandler.ChannelConnected

		INSN_1823E15AC:
		System.Action`1<VivoxUnity.IChannelSession> channelConnecting = ProjectM.ChannelHandler.ChannelConnecting

		if (channelConnecting == 0)
            goto INSN_1823E15F9
        endif

		channelConnecting.Invoke()

		INSN_1823E15F9:
		return

		INSN_1823E1614:
		System.Action`1<VivoxUnity.IChannelSession> channelDisconnected = ProjectM.ChannelHandler.ChannelDisconnected

		if (channelDisconnected == 0)
            goto INSN_1823E1662
        endif

		channelDisconnected.Invoke()

		INSN_1823E1662:
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor()

		INSN_1823E16D6:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChannelHandler
	System.Void .ctor()

		base..ctor()
		return



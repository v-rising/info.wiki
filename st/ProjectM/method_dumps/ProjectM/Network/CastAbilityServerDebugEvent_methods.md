Type: CastAbilityServerDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CastAbilityServerDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.Network.NetworkSync.WriteNetworkId()
		  = this.

		netBuffer.Write()

		if ( != 0)

		    T value = .Value
		      = .

		    netBuffer.Write()

		    T value2 = .Value
		      = .

		    netBuffer.Write()

		    T value3 = .Value
		      = .

		    netBuffer.Write()
		endif
        

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CastAbilityServerDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Who = networkId

		System.Boolean boolean = netBuffer.ReadBoolean()

		if (boolean == False)
		    ulong local6 = 0
		    this.AimPosition = local6
		    this.AimPosition.has_value = local6
		else

		    System.Single single = netBuffer.ReadSingle()

		    System.Single single2 = netBuffer.ReadSingle()

		    System.Single single3 = netBuffer.ReadSingle()
		    ulong local13 = 0

		    ..ctor()
		    this.AimPosition = local13
		endif
        

		System.Int32 int32 = netBuffer.ReadInt32()
		this.AbilityGroup = int32
		return



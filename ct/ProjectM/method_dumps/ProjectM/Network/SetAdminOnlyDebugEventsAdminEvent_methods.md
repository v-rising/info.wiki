Type: SetAdminOnlyDebugEventsAdminEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetAdminOnlyDebugEventsAdminEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetAdminOnlyDebugEventsAdminEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Boolean boolean = netBuffer.ReadBoolean()
		this.Active = boolean
		return



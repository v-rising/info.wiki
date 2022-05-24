Type: OverrideVampireAttackPowerDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.OverrideVampireAttackPowerDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.OverrideVampireAttackPowerDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Single single = netBuffer.ReadFloat()
		this.Value = single
		return



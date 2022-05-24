Type: SpawnDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SpawnDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()

		netBuffer.Write()
		System.Single single = this.Position.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Position.z

		netBuffer.Write(single2) //(Single source)

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		netBuffer.Write()
		System.Boolean control = this.Control

		netBuffer.Write(control) //(Boolean value)
		System.Boolean roam = this.Roam

		netBuffer.Write(roam) //(Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SpawnDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.PrefabGuid = int32

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()

		System.Single single3 = netBuffer.ReadFloat()
		this.Position.z = single3

		System.Single single4 = netBuffer.ReadFloat()

		System.Single single5 = netBuffer.ReadFloat()
		single2 = single5

		System.Single single6 = netBuffer.ReadFloat()
		single = single6

		System.Single single7 = netBuffer.ReadFloat()
		single4 = single2
		single4 = single
		single4 = single7
		this.Rotation = single4

		System.Byte byte = netBuffer.ReadByte()
		this.Team = byte

		System.Boolean boolean = netBuffer.ReadBoolean()
		this.Control = boolean

		System.Boolean boolean2 = netBuffer.ReadBoolean()
		this.Roam = boolean2
		return



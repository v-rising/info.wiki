Type: DestroyDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DestroyDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.

		netBuffer.WriteFixedString128()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()
		System.Single single = this.Position.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Position.z

		netBuffer.Write(single2) //(Single source)
		System.Int32 amount = this.Amount

		netBuffer.Write(amount) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DestroyDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		Unity.Collections.FixedString128 fixedString128 = .ReadFixedString128()
		  = fixedString128.
		System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		System.Byte byte00144 = fixedString128.bytes.offset0064.byte0014
		System.Byte byte00145 = fixedString128.bytes.offset0080.byte0014
		System.Byte byte00146 = fixedString128.bytes.offset0096.byte0014
		this.What = constant2
		this. = 
		this. = byte0014
		this. = byte00142
		this. = byte00143
		this. = byte00144
		this. = byte00145
		this. = byte00146

		System.Byte byte = netBuffer.ReadByte()
		this.Where = byte

		System.Int32 int32 = netBuffer.ReadInt32()
		this.PrefabGuid = int32

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()

		System.Single single3 = netBuffer.ReadFloat()
		this.Position.z = single3

		System.Int32 int322 = netBuffer.ReadInt32()
		this.Amount = int322
		return



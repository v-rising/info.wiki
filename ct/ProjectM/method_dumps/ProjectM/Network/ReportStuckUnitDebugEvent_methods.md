Type: ReportStuckUnitDebugEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReportStuckUnitDebugEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		Unity.Collections.FixedString128 message = this.Message
		  = this.
		System.Byte byte0014 = this.Message.bytes.offset0016.byte0014
		System.Byte byte00142 = this.Message.bytes.offset0032.byte0014
		System.Byte byte00143 = this.Message.bytes.offset0048.byte0014
		System.Byte byte00144 = this.Message.bytes.offset0064.byte0014
		System.Byte byte00145 = this.Message.bytes.offset0080.byte0014
		System.Byte byte00146 = this.Message.bytes.offset0096.byte0014

		netBuffer.WriteFixedString128(message) //(FixedString128 text)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReportStuckUnitDebugEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()

		Unity.Collections.FixedString128 fixedString128 = .ReadFixedString128()
		this.Message = constant4
		  = fixedString128.
		this. = single
		System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		this.Message.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		this.Message.bytes.offset0032.byte0014 = byte00142
		System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		this.Message.bytes.offset0048.byte0014 = byte00143
		System.Byte byte00144 = fixedString128.bytes.offset0064.byte0014
		this.Message.bytes.offset0064.byte0014 = byte00144
		System.Byte byte00145 = fixedString128.bytes.offset0080.byte0014
		this.Message.bytes.offset0080.byte0014 = byte00145
		System.Byte byte00146 = fixedString128.bytes.offset0096.byte0014
		this.Message.bytes.offset0096.byte0014 = byte00146
		return



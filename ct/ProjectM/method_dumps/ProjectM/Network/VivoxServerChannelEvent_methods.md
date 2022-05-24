Type: VivoxServerChannelEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.VivoxServerChannelEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.

		netBuffer.WriteFixedString512()
		Unity.Collections.FixedString128 channel = this.Channel
		  = this.
		System.Byte byte0014 = this.Channel.bytes.offset0016.byte0014
		System.Byte byte00142 = this.Channel.bytes.offset0032.byte0014
		System.Byte byte00143 = this.Channel.bytes.offset0048.byte0014
		System.Byte byte00144 = this.Channel.bytes.offset0064.byte0014
		System.Byte byte00145 = this.Channel.bytes.offset0080.byte0014
		System.Byte byte00146 = this.Channel.bytes.offset0096.byte0014

		netBuffer.WriteFixedString128(channel) //(FixedString128 text)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.VivoxServerChannelEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		Unity.Collections.FixedString512 fixedString512 = .ReadFixedString512()
		  = fixedString512.
		this. = constant3
		this. = 
		this. = constant3
		this. = 
		this. = constant3
		this. = 
		this. = constant3
		this. = 

		Unity.Collections.FixedString128 fixedString128 = .ReadFixedString128()
		this.Channel = constant7
		  = fixedString128.
		this. = 
		System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		this.Channel.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		this.Channel.bytes.offset0032.byte0014 = byte00142
		System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		this.Channel.bytes.offset0048.byte0014 = byte00143
		System.Byte byte00144 = fixedString128.bytes.offset0064.byte0014
		this.Channel.bytes.offset0064.byte0014 = byte00144
		System.Byte byte00145 = fixedString128.bytes.offset0080.byte0014
		this.Channel.bytes.offset0080.byte0014 = byte00145
		System.Byte byte00146 = fixedString128.bytes.offset0096.byte0014
		this.Channel.bytes.offset0096.byte0014 = byte00146
		return



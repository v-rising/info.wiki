Type: VivoxServerLoginEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.VivoxServerLoginEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.

		netBuffer.WriteFixedString512()
		Unity.Collections.FixedString128 issuer = this.Issuer
		  = this.
		System.Byte byte0014 = this.Issuer.bytes.offset0016.byte0014
		System.Byte byte00142 = this.Issuer.bytes.offset0032.byte0014
		System.Byte byte00143 = this.Issuer.bytes.offset0048.byte0014
		System.Byte byte00144 = this.Issuer.bytes.offset0064.byte0014
		System.Byte byte00145 = this.Issuer.bytes.offset0096.byte0014

		netBuffer.WriteFixedString128(issuer) //(FixedString128 text)
		Unity.Collections.FixedString128 domain = this.Domain
		  = this.
		System.Byte byte00146 = this.Domain.bytes.offset0016.byte0014
		System.Byte byte00147 = this.Domain.bytes.offset0032.byte0014
		System.Byte byte00148 = this.Domain.bytes.offset0048.byte0014
		System.Byte byte00149 = this.Domain.bytes.offset0064.byte0014
		System.Byte byte001410 = this.Domain.bytes.offset0096.byte0014

		netBuffer.WriteFixedString128(domain) //(FixedString128 text)
		Unity.Collections.FixedString128 aPIEndpoint = this.APIEndpoint
		  = this.
		System.Byte byte001411 = this.APIEndpoint.bytes.offset0016.byte0014
		System.Byte byte001412 = this.APIEndpoint.bytes.offset0032.byte0014
		System.Byte byte001413 = this.APIEndpoint.bytes.offset0048.byte0014
		System.Byte byte001414 = this.APIEndpoint.bytes.offset0064.byte0014
		System.Byte byte001415 = this.APIEndpoint.bytes.offset0096.byte0014

		netBuffer.WriteFixedString128(aPIEndpoint) //(FixedString128 text)
		Unity.Collections.FixedString64 username = this.Username
		  = this.
		System.Byte byte001416 = this.Username.bytes.offset0016.byte0014
		System.Byte byte001417 = this.Username.bytes.offset0032.byte0014

		netBuffer.WriteFixedString64(username) //(FixedString64 text)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.VivoxServerLoginEvent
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
		this.Issuer = constant8
		  = fixedString128.
		this. = 
		System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		this.Issuer.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		this.Issuer.bytes.offset0032.byte0014 = byte00142
		System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		this.Issuer.bytes.offset0048.byte0014 = byte00143
		System.Byte byte00144 = fixedString128.bytes.offset0064.byte0014
		this.Issuer.bytes.offset0064.byte0014 = byte00144
		System.Byte byte00145 = fixedString128.bytes.offset0080.byte0014
		this.Issuer.bytes.offset0080.byte0014 = byte00145
		System.Byte byte00146 = fixedString128.bytes.offset0096.byte0014
		this.Issuer.bytes.offset0096.byte0014 = byte00146

		Unity.Collections.FixedString128 fixedString1282 = .ReadFixedString128()
		this.Domain = constant10
		  = fixedString1282.
		this. = byte00146
		System.Byte byte00147 = fixedString1282.bytes.offset0016.byte0014
		this.Domain.bytes.offset0016.byte0014 = byte00147
		System.Byte byte00148 = fixedString1282.bytes.offset0032.byte0014
		this.Domain.bytes.offset0032.byte0014 = byte00148
		System.Byte byte00149 = fixedString1282.bytes.offset0048.byte0014
		this.Domain.bytes.offset0048.byte0014 = byte00149
		System.Byte byte001410 = fixedString1282.bytes.offset0064.byte0014
		this.Domain.bytes.offset0064.byte0014 = byte001410
		System.Byte byte001411 = fixedString1282.bytes.offset0080.byte0014
		this.Domain.bytes.offset0080.byte0014 = byte001411
		System.Byte byte001412 = fixedString1282.bytes.offset0096.byte0014
		this.Domain.bytes.offset0096.byte0014 = byte001412

		Unity.Collections.FixedString128 fixedString1283 = .ReadFixedString128()
		this.APIEndpoint = constant12
		  = fixedString1283.
		this. = byte001412
		System.Byte byte001413 = fixedString1283.bytes.offset0016.byte0014
		this.APIEndpoint.bytes.offset0016.byte0014 = byte001413
		System.Byte byte001414 = fixedString1283.bytes.offset0032.byte0014
		this.APIEndpoint.bytes.offset0032.byte0014 = byte001414
		System.Byte byte001415 = fixedString1283.bytes.offset0048.byte0014
		this.APIEndpoint.bytes.offset0048.byte0014 = byte001415
		System.Byte byte001416 = fixedString1283.bytes.offset0064.byte0014
		this.APIEndpoint.bytes.offset0064.byte0014 = byte001416
		System.Byte byte001417 = fixedString1283.bytes.offset0080.byte0014
		this.APIEndpoint.bytes.offset0080.byte0014 = byte001417
		System.Byte byte001418 = fixedString1283.bytes.offset0096.byte0014
		this.APIEndpoint.bytes.offset0096.byte0014 = byte001418

		Unity.Collections.FixedString64 fixedString64 = .ReadFixedString64()
		this.Username = constant13
		  = fixedString64.
		this. = byte001418
		System.Byte byte001419 = fixedString64.bytes.offset0016.byte0014
		this.Username.bytes.offset0016.byte0014 = byte001419
		System.Byte byte001420 = fixedString64.bytes.offset0032.byte0014
		this.Username.bytes.offset0032.byte0014 = byte001420
		return



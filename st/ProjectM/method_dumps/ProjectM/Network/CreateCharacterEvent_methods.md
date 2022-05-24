Type: CreateCharacterEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CreateCharacterEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Byte skintoneIndex = this.SkintoneIndex

		netBuffer.Write(skintoneIndex) //(Byte source)
		System.Byte faceIndex = this.FaceIndex

		netBuffer.Write(faceIndex) //(Byte source)
		System.Byte eyeColorIndex = this.EyeColorIndex

		netBuffer.Write(eyeColorIndex) //(Byte source)
		System.Byte hairStyleIndex = this.HairStyleIndex

		netBuffer.Write(hairStyleIndex) //(Byte source)
		System.Byte hairColorIndex = this.HairColorIndex

		netBuffer.Write(hairColorIndex) //(Byte source)
		System.Byte featuresIndex = this.FeaturesIndex

		netBuffer.Write(featuresIndex) //(Byte source)
		System.Byte accessoriesIndex = this.AccessoriesIndex

		netBuffer.Write(accessoriesIndex) //(Byte source)
		Unity.Collections.FixedString64 name = this.Name
		  = this.
		System.Byte byte0014 = this.Name.bytes.offset0016.byte0014
		System.Byte byte00142 = this.Name.bytes.offset0032.byte0014

		netBuffer.WriteFixedString64(name) //(FixedString64 text)
		ProjectM.Network.NetworkId spawnLocationIcon = this.SpawnLocationIcon

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnLocationIcon) //(NetBufferOut& netBuffer, NetworkId networkId)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CreateCharacterEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()
		this.GenderIndex = byte

		System.Byte byte2 = netBuffer.ReadByte()
		this.SkintoneIndex = byte2

		System.Byte byte3 = netBuffer.ReadByte()
		this.FaceIndex = byte3

		System.Byte byte4 = netBuffer.ReadByte()
		this.EyeColorIndex = byte4

		System.Byte byte5 = netBuffer.ReadByte()
		this.HairStyleIndex = byte5

		System.Byte byte6 = netBuffer.ReadByte()
		this.HairColorIndex = byte6

		System.Byte byte7 = netBuffer.ReadByte()
		this.FeaturesIndex = byte7

		System.Byte byte8 = netBuffer.ReadByte()
		this.AccessoriesIndex = byte8

		Unity.Collections.FixedString64 fixedString64 = .ReadFixedString64()
		this.Name = constant5
		  = fixedString64.
		this. = 
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		this.Name.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.Name.bytes.offset0032.byte0014 = byte00142

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpawnLocationIcon = networkId
		return



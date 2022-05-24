Type: RequiredComponentMetadata


	Generated Pseudocode:

	Declaring Type: ProjectM.RequiredComponentMetadata
	System.Void Serialize(Stunlock.Network.NetBufferOut& writer)
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.

		writer.WriteFixedString512()
		System.Int32 savedTypeIndex = this.SavedTypeIndex

		writer.Write(savedTypeIndex) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RequiredComponentMetadata
	static ProjectM.RequiredComponentMetadata Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		Unity.Collections.FixedString512 fixedString512 = .ReadFixedString512()
		  = fixedString512.

		[instruction error - managed method being called is null]
		netBuffer. = constant3
		netBuffer. = 
		netBuffer. = constant3
		netBuffer. = 
		netBuffer. = constant3
		netBuffer. = 
		netBuffer. = constant3
		netBuffer. = 
		netBuffer.m_data = il2cppMethodInfo
		return netBuffer



Type: RevealedMapEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.RevealedMapEvent
	static ProjectM.RevealedMapEvent CreateEvent(ProjectM.Terrain.WorldZoneId worldZoneId, Unity.Entities.DynamicBuffer`1<ProjectM.UserMapZonePackedRevealElement> revealedBuffer)

		System.Int32 length = il2cppMethodInfo.Length

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		System.Int32 length2 = il2cppMethodInfo.Length

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ProjectM.UserMapZonePackedRevealElement>()
		System.Int32 local9 = int32 * length2

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy()
		return worldZoneId



	Generated Pseudocode:

	Declaring Type: ProjectM.RevealedMapEvent
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		ulong local3 = 0

		[instruction error - managed method being called is null]

		netBuffer.Write(local3) //(Int32 source)
		ulong local5 = 0

		[instruction error - managed method being called is null]

		netBuffer.Write(local5) //(Int32 source)
		System.Int32 packedBufferLength = this.PackedBufferLength

		netBuffer.Write(packedBufferLength) //(Int32 source)
		ulong local9 = 0

		if (this.PackedBufferLength > local9)

		    netBuffer.Write(packedBufferLength) //(Byte source)
		    local9 += 1
		endif
        
		  = this.

		netBuffer.Write(packedBufferLength) //(Boolean value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RevealedMapEvent
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Int32 int32 = netBuffer.ReadInt32()
		this.WorldZoneId = int32

		System.Int32 int322 = netBuffer.ReadInt32()
		this. = int322

		System.Int32 int323 = netBuffer.ReadInt32()
		this. = int323

		System.Int32 int324 = netBuffer.ReadInt32()
		ulong local10 = 0
		this.PackedBufferLength = int324

		if (int324 > 0)

		    System.Byte byte = netBuffer.ReadByte()
		    this.PackedRevealData = byte
		    local10 += 1
		endif
        

		System.Boolean boolean = netBuffer.ReadBoolean()
		this. = boolean
		return



Type: V1


	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayHeaders/V1
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)

		netBuffer.Write()
		System.Int32 assetsRevision = this.AssetsRevision

		netBuffer.Write(assetsRevision) //(Int32 source)
		System.Boolean completelyRecorded = this.CompletelyRecorded

		netBuffer.Write(completelyRecorded) //(Boolean value)
		System.Int32 hailMessagePositionBits = this.HailMessagePositionBits

		netBuffer.Write(hailMessagePositionBits) //(Int32 source)
		System.Int32 hailMessageLengthBits = this.HailMessageLengthBits

		netBuffer.Write(hailMessageLengthBits) //(Int32 source)

		if (this.HailMessageLengthBits > 0)
		    Unity.Collections.NativeArray`1<System.Byte> hailMessage = this.HailMessage

		    netBuffer.Write(hailMessage) //(NativeArray`1 source)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayHeaders/V1
	static System.Boolean TryDeserialize(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Replays.ReplayHeaders/V1& header)

		System.Int32 int32 = netBuffer.ReadInt32()
		header.GameplayVersion = int32

		System.Int32 int322 = netBuffer.ReadInt32()
		header.AssetsRevision = int322

		System.Boolean boolean = netBuffer.ReadBoolean()
		header.CompletelyRecorded = boolean

		System.Int32 int323 = netBuffer.ReadInt32()
		header.HailMessagePositionBits = int323

		System.Int32 int324 = netBuffer.ReadInt32()
		header.HailMessageLengthBits = int324

		System.Int32 int325 = Stunlock.Network.NetUtility.BytesToHoldBits(int324) //(Int32 numBits)
		ulong local15 = 0
		header.HailMessage = local15
		header.HailMessage.m_Length = local15

		Unity.Collections.NativeArray`1<System.Byte> nativeArray = .ReadBytes()
		header.HailMessage = constant4
		return True

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local22 = 0
		return local22



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayHeaders/V1
	static System.Void .cctor()
		ulong local0 = 0

		..ctor("B187D6B8-89EB-4A26-B2E5-F461057568CC") //(String g)
		ProjectM.Replays.ReplayHeaders/V1.HeaderVersionGuid = local0
		return



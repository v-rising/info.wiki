Type: Snapshot_cbkfhfcjb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cbkfhfcjb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AchievementInProgressElement>& buffer_AchievementInProgressElement)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local10 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		ulong local13 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local13, 1) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (item != 0)

		    System.Int32 length = .Length

		    netBuffer.Write(length) //(Int32 source)

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_AchievementInProgressElement item2 = .Item
		        ProjectM.PrefabGUID local24 = item2.AchievementPrefabGuid

		        netBuffer.Write()
		        ulong local25 = 0

		        System.Int32 int32 = netBuffer.WriteRangedInteger(local25, 1000, 1000) //(Int32 min, Int32 max, Int32 value)
		        local6 += 1

		        System.Int32 length3 = .Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cbkfhfcjb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AchievementInProgressElement> buffer_AchievementInProgressElement)
		ulong local4 = 0
		ulong local6 = 0
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int64 local7 = 1
		ulong local8 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local8, local7) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Int32 int32 = netBuffer.ReadInt32()

		    buffer_AchievementInProgressElement.Clear()

		    if (int32 > 0)

		        System.Int32 int322 = netBuffer.ReadInt32()
		        ulong local16 = 0
		        System.Int64 local17 = 1000

		        System.Int32 int323 = netBuffer.ReadRangedInteger(local16, local17) //(Int32 min, Int32 max)

		        System.Int32 int324 = buffer_AchievementInProgressElement.Add()

		        if (int32 == 0)
		        endif
                
		        return



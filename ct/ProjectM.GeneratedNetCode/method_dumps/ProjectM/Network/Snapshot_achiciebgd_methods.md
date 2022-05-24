Type: Snapshot_achiciebgd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_achiciebgd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement>& buffer_ProgressionBookBlueprintElement, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookRecipeElement>& buffer_ProgressionBookRecipeElement, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement>& buffer_ProgressionBookShapeshiftElement, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookTechElement>& buffer_ProgressionBookTechElement)
		ulong local9 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local11 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local9 += 1
		ulong local13 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local9, local13, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (item != 0)

		    System.Int32 length = netBuffer.Length

		    netBuffer.Write(length) //(Int32 source)

		    System.Int32 length2 = netBuffer.Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_ProgressionBookBlueprintElement item2 = netBuffer.Item
		        ProjectM.PrefabGUID local24 = item2.Blueprint

		        netBuffer.Write()
		        local9 += 1

		        System.Int32 length3 = netBuffer.Length
		    endif
            

		    if (item == 0)
                goto INSN_1848B6345
            endif

		    System.Int32 length4 = netBuffer.Length

		    netBuffer.Write(length4) //(Int32 source)

		    System.Int32 length5 = netBuffer.Length

		    if (length5 <= 0)
                goto INSN_1848B6345
            endif

		    ProjectM.Network.Snapshot_ProgressionBookRecipeElement item3 = netBuffer.Item
		    ProjectM.PrefabGUID local31 = item3.Recipe

		    netBuffer.Write()
		    local9 += 1

		    System.Int32 length6 = netBuffer.Length

		    INSN_1848B6345:

		    if (item == 0)
                goto INSN_1848B63E5
            endif

		    System.Int32 length7 = netBuffer.Length

		    netBuffer.Write(length7) //(Int32 source)

		    System.Int32 length8 = netBuffer.Length

		    if (length8 <= 0)
                goto INSN_1848B63E5
            endif

		    ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement item4 = netBuffer.Item
		    ProjectM.PrefabGUID local38 = item4.Shapeshift

		    netBuffer.Write()
		    local9 += 1

		    System.Int32 length9 = netBuffer.Length

		    INSN_1848B63E5:

		    if (item == 0)
                goto INSN_1848B6483
            endif

		    System.Int32 length10 = netBuffer.Length

		    netBuffer.Write(length10) //(Int32 source)

		    System.Int32 length11 = netBuffer.Length

		    if (length11 <= 0)
                goto INSN_1848B6483
            endif

		    ProjectM.Network.Snapshot_ProgressionBookTechElement item5 = netBuffer.Item
		    ProjectM.PrefabGUID local45 = item5.Tech

		    netBuffer.Write()
		    local9 += 1

		    System.Int32 length12 = netBuffer.Length

		    INSN_1848B6483:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_achiciebgd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement> buffer_ProgressionBookBlueprintElement, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookRecipeElement> buffer_ProgressionBookRecipeElement, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement> buffer_ProgressionBookShapeshiftElement, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookTechElement> buffer_ProgressionBookTechElement)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int64 local9 = 4
		ulong local10 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local7, local10, local9) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (local7 != 0)

		    System.Int32 int32 = netBuffer.ReadInt32()

		    buffer_ProgressionBookBlueprintElement.Clear()

		    if (int32 > 0)

		        System.Int32 int322 = netBuffer.ReadInt32()

		        System.Int32 int323 = buffer_ProgressionBookBlueprintElement.Add()

		        if (int32 == 0)
		        endif
                

		        if (local7 != 0)

		            System.Int32 int324 = netBuffer.ReadInt32()

		            .Clear()

		            if (int324 > 0)

		                System.Int32 int325 = netBuffer.ReadInt32()

		                System.Int32 int326 = .Add(int325) //(T elem)

		                if (int324 == 0)
		                endif
                        

		                if (local7 != 0)

		                    System.Int32 int327 = netBuffer.ReadInt32()

		                    .Clear()

		                    if (int327 > 0)

		                        System.Int32 int328 = netBuffer.ReadInt32()

		                        System.Int32 int329 = .Add(int328) //(T elem)

		                        if (int327 == 0)
		                        endif
                                

		                        if (local7 != 0)

		                            System.Int32 int3210 = netBuffer.ReadInt32()

		                            .Clear()

		                            if (int3210 > 0)

		                                System.Int32 int3211 = netBuffer.ReadInt32()

		                                System.Int32 int3212 = .Add(int3211) //(T elem)

		                                if (int3210 == 0)
		                                endif
                                        
		                                return



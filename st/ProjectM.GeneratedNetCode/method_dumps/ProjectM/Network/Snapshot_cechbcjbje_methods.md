Type: Snapshot_cechbcjbje


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cechbcjbje
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 2) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 2 = 2

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)
		        System.Object[] local17 = new System.Object[4]
		        ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		        if (local17 != 0)

		            if (local17 == 0)
                        goto INSN_182B2BEEB
                    endif
		        endif
                
		        local17[0] = local17

		        if (local17 == 0)
                    goto INSN_182B2BCD6
                endif

		        if (local17 == 0)
                    goto INSN_182B2BF0B
                endif

		        INSN_182B2BCD6:
		        local17[1] = local17

		        if (local17 == 0)
                    goto INSN_182B2BD28
                endif

		        if (local17 == 0)
                    goto INSN_182B2BF2B
                endif

		        INSN_182B2BD28:
		        local17[2] = local17

		        if (local17 == 0)
                    goto INSN_182B2BD7A
                endif

		        if (local17 == 0)
                    goto INSN_182B2BF4B
                endif

		        INSN_182B2BD7A:
		        local17[3] = local17

		        System.String string = System.String.Format("Synced Float '(float)Durability_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local17) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_182B2BDE7
                endif

		        INSN_182B2BDE7:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_182B2BDFE
                endif

		        INSN_182B2BDFE:

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, -100, -100, 10000, local28) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_182B2BEB5
            endif
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_182B2BEB5
            endif
		    ProjectM.Network.NetworkId equippable_EquipTarget = this.Equippable_EquipTarget

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equippable_EquipTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_182B2BEB5:
		    return
		    throw new System.NullReferenceException()

		    INSN_182B2BEEB:

		    INSN_182B2BF0B:

		    INSN_182B2BF2B:

		    INSN_182B2BF4B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cechbcjbje
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 2) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, -100, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.Durability_Value = single
		    endif
            

		    if (local3 == 0)
                goto INSN_182B2BA47
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_182B2BA47
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Equippable_EquipTarget = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182B2BA47:
		    return



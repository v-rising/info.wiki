Type: ReceivePacketJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem/ReceivePacketJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.ReceivedPacket> receivedPacketType = this.ReceivedPacketType

		Unity.Collections.NativeArray`1<ProjectM.Network.ReceivedPacket> nativeArray = .GetNativeArray<ProjectM.Network.ReceivedPacket>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.ReceivedPacketBuffer> receivedPacketBufferType = this.ReceivedPacketBufferType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.ReceivedPacketBuffer> bufferAccessor = .GetBufferAccessor<ProjectM.Network.ReceivedPacketBuffer>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    this.ReceivePacket()
		    local10 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem/ReceivePacketJob
	System.Void ReceivePacket(ProjectM.Network.ReceivedPacket& packetMetaData, Unity.Entities.DynamicBuffer`1<ProjectM.Network.ReceivedPacketBuffer> receivedPacketBuffer)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 88 = 88

		if (packetMetaData.Skip == local4)

		    Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		    ..ctor()

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Network.NetworkSync.ReadTerrainChunk(local3) //(NetBufferIn& netBuffer)

		    .ReadPadBits()

		    System.Byte byte = .ReadByte()

		    if (byte != constant43)

		        ProjectM.Network.ReceivePacketSystem/EntityHeader entityHeader = ProjectM.Network.ReceivePacketSystem.ReadEntityHeader(local3) //(NetBufferIn& netBuffer)
		        System.Boolean fullNetworkedIdAndPrefabGuid = entityHeader.FullNetworkedIdAndPrefabGuid

		        System.Boolean boolean = .TryGetValue()

		        if (boolean != False)

		            if (fullNetworkedIdAndPrefabGuid == False)

		                System.Boolean boolean2 = .Add(local4) //(T item)
		            endif
                    

		            System.Boolean boolean3 = .HasComponent(local4) //(Entity entity)

		            if (boolean3 == False)
                        goto INSN_18023CD11
                    endif

		            T item = .Item

		            .set_Item(local4, local4) //(Entity entity, T value)

		            INSN_18023CD11:

		            System.Boolean boolean4 = .HasComponent(local4) //(Entity entity)

		            if (boolean4 != False)
                        goto INSN_18023CE99
                    endif
		            System.Int64 local25 = 4
		            System.Object[] local26 = new System.Object[4]
		            local26[0] = local26
		            local26[1] = local19
		            local26[2] = local28
		            local26[3] = local29

		            System.String string = System.String.Format("Networked Entity was missing Networked component. NetworkId: {0}:{1}, Entity: {2}:{3}", local26) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)

		            INSN_18023CE99:

		            System.Boolean boolean5 = .HasComponent(local4) //(Entity entity)

		            if (boolean5 != False)
                        goto INSN_18023D014
                    endif
		            System.Int64 local34 = 4
		            System.Object[] local35 = new System.Object[4]
		            local35[0] = local35
		            local35[1] = local19
		            local35[2] = local4
		            local35[3] = local36

		            System.String string2 = System.String.Format("Networked Entity was missing NetworkSnapshot component. NetworkId: {0}:{1}, Entity: {2}:{3}", local35) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string2) //(Object message)

		            INSN_18023D014:

		            ProjectM.Network.NetworkSnapshot item2 = .Item

		            if (fullNetworkedIdAndPrefabGuid != False)
                        goto INSN_18023D068
                    endif

		            ProjectM.Network.ClientNetworkSnapshotState item3 = .Item
		            System.Int32 currentFrame = this.CurrentFrame

		            .set_Item(local4, currentFrame) //(Entity entity, T value)

		            INSN_18023D068:

		            if (fullNetworkedIdAndPrefabGuid == False)
                        goto INSN_18023D0E2
                    endif

		            ..ctor()

		            this.DeserializeEntity(local3, local4) //(NetBufferIn& netBuffer, DeserializeEntityParams& data)

		            INSN_18023D0E2:

		            System.Boolean boolean6 = .TryGetValue()

		            if (boolean6 == local19)
                        goto INSN_18023D267
                    endif
		            System.Int64 local49 = 4
		            System.Object[] local50 = new System.Object[4]
		            local50[0] = local51
		            local50[1] = local51
		            local50[2] = local52
		            local50[3] = local53

		            System.String string3 = System.String.Format("Received data for a non-instantiated entity with NetworkId: {0}:{1}, Entity: {2}:{3}", local50) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string3) //(Object message)

		            INSN_18023D267:

		            if ( == string3)
                        goto INSN_18023D4FA
                    endif

		            System.Boolean boolean7 = .HasComponent(local4) //(Entity entity)

		            if (boolean7 == False)
                        goto INSN_18023D2AD
                    endif

		            ProjectM.PrefabGUID item4 = .Item
		            System.Int32 local60 = item4.GuidHash

		            INSN_18023D2AD:
		            System.Int64 local61 = 8
		            System.Object[] local62 = new System.Object[8]
		            local62[0] = local63
		            local62[1] = local63
		            local62[2] = local64
		            local62[3] = local65
		            local62[4] = local66
		            local62[5] = local67
		            local62[6] = local68
		            local62[7] = local69

		            System.String string4 = System.String.Format("ReceivePacket didn't read the exact bits that was serialized for NetworkId: {0}:{1}, Entity: {2}:{3}, Prefab: {4}, netBuffer.Position: {5}, nextPosition: {6}, startPosition: {7}", local62) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string4) //(Object message)

		            INSN_18023D4FA:
		        endif
                
		        local4 += 1
		    endif
            
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem/ReceivePacketJob
	System.Void DeserializeEntity(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)



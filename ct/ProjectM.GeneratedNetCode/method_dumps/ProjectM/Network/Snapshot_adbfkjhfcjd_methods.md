Type: Snapshot_adbfkjhfcjd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbfkjhfcjd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 8 = 8
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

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
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184D7ABF8
            endif
		    System.Int32 inputCommandData_LastClientFrameReceivedByServer = this.InputCommandData_LastClientFrameReceivedByServer

		    netBuffer.Write(inputCommandData_LastClientFrameReceivedByServer) //(Int32 source)
		endif
        

		if (item == 0)
            goto INSN_184D7AD62
        endif
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (item == 0)
            goto INSN_184D7ACC2
        endif

		netBuffer.Write()
		System.Single single = this.InputCommandState_LastTranslation.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.InputCommandState_LastTranslation.z

		netBuffer.Write(single2) //(Single source)

		INSN_184D7ACC2:

		if (item == 0)
            goto INSN_184D7ACF8
        endif
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteQuaternion2D()

		INSN_184D7ACF8:

		if (item == 0)
            goto INSN_184D7AD2D
        endif

		netBuffer.Write()
		System.Single single3 = this.InputCommandState_Translation.y

		netBuffer.Write(single3) //(Single source)
		System.Single single4 = this.InputCommandState_Translation.z

		netBuffer.Write(single4) //(Single source)

		INSN_184D7AD2D:

		if (item == 0)
            goto INSN_184D7AD62
        endif

		netBuffer.Write()
		System.Single single5 = this.InputCommandState_Velocity.y

		netBuffer.Write(single5) //(Single source)
		System.Single single6 = this.InputCommandState_Velocity.z

		netBuffer.Write(single6) //(Single source)

		INSN_184D7AD62:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbfkjhfcjd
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

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Double double = netBuffer.ReadDouble()
		    endif
            

		    if (boolean2 == False)
                goto INSN_184D7A93E
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.InputCommandData_LastClientFrameReceivedByServer = int32
		endif
        

		if (local3 == 0)
            goto INSN_184D7AA5A
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_184D7A9B3
        endif

		System.Single single = netBuffer.ReadFloat()
		this.InputCommandState_LastTranslation = single

		System.Single single2 = netBuffer.ReadFloat()
		this.InputCommandState_LastTranslation.y = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.InputCommandState_LastTranslation.z = single3

		INSN_184D7A9B3:

		if (boolean4 == False)
            goto INSN_184D7A9F1
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.InputCommandState_Rotation = constant29

		INSN_184D7A9F1:

		if (boolean5 == False)
            goto INSN_184D7AA23
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.InputCommandState_Translation = single4

		System.Single single5 = netBuffer.ReadFloat()
		this.InputCommandState_Translation.y = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.InputCommandState_Translation.z = single6

		INSN_184D7AA23:

		if (boolean6 == False)
            goto INSN_184D7AA5A
        endif

		System.Single single7 = netBuffer.ReadFloat()
		this.InputCommandState_Velocity = single7

		System.Single single8 = netBuffer.ReadFloat()
		this.InputCommandState_Velocity.y = single8

		System.Single single9 = netBuffer.ReadFloat()
		this.InputCommandState_Velocity.z = single9

		INSN_184D7AA5A:
		return



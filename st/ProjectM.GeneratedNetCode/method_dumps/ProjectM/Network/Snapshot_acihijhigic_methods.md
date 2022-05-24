Type: Snapshot_acihijhigic


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acihijhigic
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AllyPermission>& buffer_AllyPermission, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction>& buffer_QueuedWorkstationCraftAction, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer>& buffer_RespawnPointOwnerBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_UnlockedWaypointElement>& buffer_UnlockedWaypointElement, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_UserMapZoneElement>& buffer_UserMapZoneElement)
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 44 = 44
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local12 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local10 += 1
		ulong local14 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local9, local14, 18) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    endif
            

		    if (item == 0)
                goto INSN_182FCC6FF
            endif

		    System.Int32 length = .Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local41 = 0

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_182FCC6F7
            endif

		    T item2 = .Item
		    ulong local46 = 0
		      = .
		    System.Int32 3 = 3

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, local46) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()
		    local41 += 1

		    System.Int32 length3 = .Length

		    INSN_182FCC6F7:

		    INSN_182FCC6FF:

		    if ( == 0)
                goto INSN_182FCC747
            endif
		    System.Int32 19 = 19

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length3) //(Boolean value)

		    if (length3 == 0)
                goto INSN_182FCC747
            endif
		    System.Int32 2 = 2

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_182FCC747:

		    if (item == 0)
                goto INSN_182FCC7B9
            endif
		    System.Int32 20 = 20

		    [instruction error - managed method being called is null]
		    length3 = int322

		    netBuffer.Write(int322) //(Boolean value)

		    if (length3 == 0)
                goto INSN_182FCC7B9
            endif
		    ProjectM.Network.NetworkId controller_Controlled = this.Controller_Controlled

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, controller_Controlled) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_182FCC7B9:

		    if (item == 0)
                goto INSN_182FCC814
            endif
		    System.Int32 21 = 21

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_182FCC814
            endif
		    ProjectM.Network.NetworkId cryptSelection_CryptSelectorNetworkId = this.CryptSelection_CryptSelectorNetworkId

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, cryptSelection_CryptSelectorNetworkId) //(NetBufferOut& netBuffer, NetworkId networkId)

		    INSN_182FCC814:

		    if ( == 0)
                goto INSN_182FCC850
            endif
		    System.Int32 22 = 22

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_182FCC850
            endif
		    System.Boolean _Value = this.Emoter_IsEmoting._Value

		    netBuffer.Write(_Value) //(Boolean value)

		    INSN_182FCC850:

		    if ( == 0)
                goto INSN_182FCC943
            endif
		    System.Int32 23 = 23

		    [instruction error - managed method being called is null]
		    System.Int32 25 = 25

		    [instruction error - managed method being called is null]
		    System.Int32 26 = 26

		    [instruction error - managed method being called is null]
		    System.Int32 27 = 27

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    netBuffer.Write(boolean3) //(Boolean value)

		    netBuffer.Write(boolean3) //(Boolean value)

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_182FCC8FB
            endif
		    System.Int32 experience_MaxLevel = this.Experience_MaxLevel

		    netBuffer.Write(experience_MaxLevel) //(Int32 source)

		    INSN_182FCC8FB:
		    System.Boolean experience_ShowHighlight = this.Experience_ShowHighlight

		    netBuffer.Write(experience_ShowHighlight) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_182FCC91D
            endif
		    System.Int32 experience_SpentProgressionPoints = this.Experience_SpentProgressionPoints

		    netBuffer.Write(experience_SpentProgressionPoints) //(Int32 source)

		    INSN_182FCC91D:

		    if (boolean3 == False)
                goto INSN_182FCC930
            endif
		    System.Int32 experience_UnlockedWisdomPoints = this.Experience_UnlockedWisdomPoints

		    netBuffer.Write(experience_UnlockedWisdomPoints) //(Int32 source)

		    INSN_182FCC930:

		    if (boolean3 == False)
                goto INSN_182FCC943
            endif
		    System.Int32 experience_Value = this.Experience_Value

		    netBuffer.Write(experience_Value) //(Int32 source)

		    INSN_182FCC943:

		    if ( == 0)
                goto INSN_182FCC9B7
            endif
		    System.Int32 28 = 28

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_182FCC9B7
            endif
		    ProjectM.Network.NetworkId inputCommandDataProxy_CommandDataEntity = this.InputCommandDataProxy_CommandDataEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, inputCommandDataProxy_CommandDataEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_182FCC9B7:

		    if ( == 0)
                goto INSN_182FCCA2B
            endif
		    System.Int32 29 = 29

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean4) //(Boolean value)

		    if (boolean4 == False)
                goto INSN_182FCCA2B
            endif
		    ProjectM.Network.NetworkId progressionMapper_ProgressionEntity = this.ProgressionMapper_ProgressionEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, progressionMapper_ProgressionEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean5 = .TryAdd()

		    INSN_182FCCA2B:
		    ulong local103 = 0

		    if ( == 0)
                goto INSN_182FCCD06
            endif

		    System.Int32 length4 = .Length

		    netBuffer.Write(length4) //(Int32 source)
		    ulong local107 = 0

		    System.Int32 length5 = .Length

		    if (length5 <= 0)
                goto INSN_182FCCD06
            endif

		    T item3 = .Item
		      = .

		    if (local103 > )
                goto INSN_182FCCB01
            endif

		    INSN_182FCCB01:
		    System.Object[] local112 = new System.Object[4]
		    local112[0] = local112
		    local112[1] = local112
		    local112[2] = local115
		    local112[3] = local115

		    System.String string = System.String.Format("Synced Float '(float)element.ProgressTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local112) //(String format, Object[] args)
		    ulong local119 = 0

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ulong local120 = 0

		    System.Single single = Unity.Mathematics.math.clamp()

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, single, local103, 3600, local123) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    netBuffer.Write(local119) //(Int32 source)
		    ulong local125 = 0
		    System.Int32 local126 = progressionMapper_ProgressionEntity.Index
		    System.Int32 3 = 3

		    System.Int32 int323 = netBuffer.WriteRangedInteger(local125, 3, local126) //(Int32 min, Int32 max, Int32 value)
		    local107 += 1

		    System.Int32 length6 = .Length

		    INSN_182FCCD06:

		    if ( == 0)
                goto INSN_182FCCE0E
            endif

		    System.Int32 length7 = .Length

		    netBuffer.Write(length7) //(Int32 source)
		    ulong local132 = 0

		    System.Int32 length8 = netBuffer.Length

		    if (length8 <= 0)
                goto INSN_182FCCE0E
            endif

		    T item4 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean6 = .TryAdd()

		    ProjectM.Network.NetworkSync.WriteNetworkId()
		    local132 += 1

		    System.Int32 length9 = netBuffer.Length

		    INSN_182FCCE0E:

		    if ( == 0)
                goto INSN_182FCCE4A
            endif
		    System.Int32 30 = 30

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length9) //(Boolean value)

		    if (length9 == 0)
                goto INSN_182FCCE4A
            endif
		    System.Boolean _Value2 = this.Shapeshift_IsShapeshifted._Value

		    netBuffer.Write(_Value2) //(Boolean value)

		    INSN_182FCCE4A:

		    if ( == 0)
                goto INSN_182FCCEBE
            endif
		    System.Int32 31 = 31

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length9) //(Boolean value)

		    if (length9 == 0)
                goto INSN_182FCCEBE
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean7 = .TryAdd()

		    INSN_182FCCEBE:

		    if ( == 0)
                goto INSN_182FCCFA5
            endif

		    System.Int32 length10 = .Length

		    netBuffer.Write(length10) //(Int32 source)
		    ulong local151 = 0

		    System.Int32 length11 = netBuffer.Length

		    if (length11 <= 0)
                goto INSN_182FCCFA5
            endif

		    ProjectM.Network.Snapshot_UnlockedWaypointElement item5 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean8 = .TryAdd()
		    local151 += 1

		    System.Int32 length12 = .Length

		    INSN_182FCCFA5:

		    if ( == 0)
                goto INSN_182FCD1A2
            endif
		    System.Int32 32 = 32

		    [instruction error - managed method being called is null]
		    System.Int32 33 = 33

		    [instruction error - managed method being called is null]
		    System.Int32 34 = 34

		    [instruction error - managed method being called is null]
		    System.Int32 37 = 37

		    [instruction error - managed method being called is null]
		    System.Int32 38 = 38

		    [instruction error - managed method being called is null]
		    System.Int32 39 = 39

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length12) //(Boolean value)

		    netBuffer.Write(length12) //(Boolean value)

		    netBuffer.Write(length12) //(Boolean value)

		    netBuffer.Write(length12) //(Boolean value)

		    netBuffer.Write(length12) //(Boolean value)

		    netBuffer.Write(length12) //(Boolean value)

		    if (length12 == 0)
                goto INSN_182FCD0BF
            endif
		      = this.

		    netBuffer.WriteFixedString64()

		    INSN_182FCD0BF:

		    if (length12 == 0)
                goto INSN_182FCD0D5
            endif
		    System.Int32 user_Generation = this.User_Generation

		    netBuffer.Write(user_Generation) //(Int32 source)

		    INSN_182FCD0D5:

		    if (length12 == 0)
                goto INSN_182FCD0EB
            endif
		    System.Int32 user_Index = this.User_Index

		    netBuffer.Write(user_Index) //(Int32 source)

		    INSN_182FCD0EB:
		    System.Boolean user_IsAdmin = this.User_IsAdmin

		    netBuffer.Write(user_IsAdmin) //(Boolean value)
		    System.Boolean user_IsConnected = this.User_IsConnected

		    netBuffer.Write(user_IsConnected) //(Boolean value)

		    if (length12 == 0)
                goto INSN_182FCD161
            endif
		    ProjectM.Network.NetworkId user_LocalCharacter = this.User_LocalCharacter

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, user_LocalCharacter) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean9 = .TryAdd()

		    INSN_182FCD161:

		    if ( == 0)
                goto INSN_182FCD17C
            endif
		    System.UInt64 user_PlatformId = this.User_PlatformId

		    netBuffer.Write(user_PlatformId) //(UInt64 source)

		    INSN_182FCD17C:
		    ulong local187 = 0

		    if ( == local187)
                goto INSN_182FCD1A5
            endif
		    System.Int32 31 = 31

		    System.Int32 int324 = netBuffer.WriteRangedInteger()

		    INSN_182FCD1A2:

		    INSN_182FCD1A5:

		    if ( == 0)
                goto INSN_182FCD8EB
            endif

		    [instruction error - managed method being called is null]
		    System.Int32 41 = 41

		    [instruction error - managed method being called is null]
		    System.Int32 42 = 42

		    [instruction error - managed method being called is null]

		    netBuffer.Write(True) //(Boolean value)

		    netBuffer.Write(True) //(Boolean value)

		    netBuffer.Write(True) //(Boolean value)

		    if (True == 0)
                goto INSN_182FCD467
            endif
		    System.Single userHealth_MaxHealth = this.UserHealth_MaxHealth

		    if (local103 > userHealth_MaxHealth)
                goto INSN_182FCD245
            endif

		    if (userHealth_MaxHealth <= 100000)
                goto INSN_182FCD3F9
            endif

		    INSN_182FCD245:
		    System.Object[] local199 = new System.Object[4]

		    if (local199 == 0)
                goto INSN_182FCD29F
            endif

		    if (local199 == 0)
                goto INSN_182FCDDF8
            endif

		    INSN_182FCD29F:
		    local199[0] = local199
		    System.Single userHealth_MaxHealth2 = this.UserHealth_MaxHealth

		    if (local199 == 0)
                goto INSN_182FCD2F7
            endif

		    if (local199 == 0)
                goto INSN_182FCDE18
            endif

		    INSN_182FCD2F7:
		    local199[1] = local199

		    if (local203 == 0)
                goto INSN_182FCD349
            endif

		    if (local203 == 0)
                goto INSN_182FCDE38
            endif

		    INSN_182FCD349:
		    local199[2] = local203

		    if (local203 == 0)
                goto INSN_182FCD39B
            endif

		    if (local203 == 0)
                goto INSN_182FCDE58
            endif

		    INSN_182FCD39B:
		    local199[3] = local203

		    System.String string2 = System.String.Format("Synced Float '(float)UserHealth_MaxHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local199) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single userHealth_MaxHealth3 = this.UserHealth_MaxHealth

		    INSN_182FCD3F9:
		    userHealth_MaxHealth2 = userHealth_MaxHealth3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_182FCD40D
            endif

		    if (userHealth_MaxHealth3 <= 100000)
                goto INSN_182FCD411
            endif

		    INSN_182FCD40D:

		    INSN_182FCD411:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_182FCD424
            endif

		    if (local103 <= 100000)
                goto INSN_182FCD427
            endif

		    INSN_182FCD424:

		    INSN_182FCD427:
		    ulong local211 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local103, local103, 100000, local212) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182FCD467:

		    if (True == 0)
                goto INSN_182FCD6A9
            endif
		    System.Single userHealth_Recovery = this.UserHealth_Recovery

		    if (local103 > userHealth_Recovery)
                goto INSN_182FCD487
            endif

		    if (userHealth_Recovery <= 100000)
                goto INSN_182FCD63E
            endif

		    INSN_182FCD487:
		    System.Object[] local214 = new System.Object[4]

		    if (local214 == 0)
                goto INSN_182FCD4E1
            endif

		    if (local214 == 0)
                goto INSN_182FCDE78
            endif

		    INSN_182FCD4E1:
		    local214[0] = local214
		    System.Single userHealth_Recovery2 = this.UserHealth_Recovery

		    if (local214 == 0)
                goto INSN_182FCD539
            endif

		    if (local214 == 0)
                goto INSN_182FCDE9E
            endif

		    INSN_182FCD539:
		    local214[1] = local214

		    if (local218 == 0)
                goto INSN_182FCD58B
            endif

		    if (local218 == 0)
                goto INSN_182FCDEBE
            endif

		    INSN_182FCD58B:
		    local214[2] = local218

		    if (local218 == 0)
                goto INSN_182FCD5DD
            endif

		    if (local218 == 0)
                goto INSN_182FCDEDE
            endif

		    INSN_182FCD5DD:
		    local214[3] = local218

		    System.String string3 = System.String.Format("Synced Float '(float)UserHealth_Recovery' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local214) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single userHealth_Recovery3 = this.UserHealth_Recovery
		    ulong local224 = 0

		    INSN_182FCD63E:
		    userHealth_Recovery2 = userHealth_Recovery3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_182FCD652
            endif

		    if (userHealth_Recovery3 <= 100000)
                goto INSN_182FCD656
            endif

		    INSN_182FCD652:

		    INSN_182FCD656:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_182FCD669
            endif

		    if (local103 <= 100000)
                goto INSN_182FCD66C
            endif

		    INSN_182FCD669:

		    INSN_182FCD66C:

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local103, local103, 100000, local227) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182FCD6A9:

		    if (True == 0)
                goto INSN_182FCD8EB
            endif
		    System.Single userHealth_Value = this.UserHealth_Value

		    if (local103 > userHealth_Value)
                goto INSN_182FCD6C9
            endif

		    if (userHealth_Value <= 100000)
                goto INSN_182FCD880
            endif

		    INSN_182FCD6C9:
		    System.Object[] local229 = new System.Object[4]

		    if (local229 == 0)
                goto INSN_182FCD723
            endif

		    if (local229 == 0)
                goto INSN_182FCDEFE
            endif

		    INSN_182FCD723:
		    local229[0] = local229
		    System.Single userHealth_Value2 = this.UserHealth_Value

		    if (local229 == 0)
                goto INSN_182FCD77B
            endif

		    if (local229 == 0)
                goto INSN_182FCDF24
            endif

		    INSN_182FCD77B:
		    local229[1] = local229

		    if (local233 == 0)
                goto INSN_182FCD7CD
            endif

		    if (local233 == 0)
                goto INSN_182FCDF44
            endif

		    INSN_182FCD7CD:
		    local229[2] = local233

		    if (local233 == 0)
                goto INSN_182FCD81F
            endif

		    if (local233 == 0)
                goto INSN_182FCDF64
            endif

		    INSN_182FCD81F:
		    local229[3] = local233

		    System.String string4 = System.String.Format("Synced Float '(float)UserHealth_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local229) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string4) //(Object message)
		    System.Single userHealth_Value3 = this.UserHealth_Value
		    ulong local239 = 0

		    INSN_182FCD880:
		    userHealth_Value2 = userHealth_Value3

		    [instruction error - managed method being called is null]

		    if (string4 != 0)
                goto INSN_182FCD894
            endif

		    if (userHealth_Value3 <= 100000)
                goto INSN_182FCD898
            endif

		    INSN_182FCD894:

		    INSN_182FCD898:

		    [instruction error - managed method being called is null]

		    if (string4 != 0)
                goto INSN_182FCD8AB
            endif

		    if (local103 <= 100000)
                goto INSN_182FCD8AE
            endif

		    INSN_182FCD8AB:

		    INSN_182FCD8AE:

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local103, local103, 100000, local242) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182FCD8EB:

		    if ( == 0)
                goto INSN_182FCD929
            endif
		    System.Int32 43 = 43

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string4 == 0)
                goto INSN_182FCD929
            endif
		    System.Int32 userHeartCount_HeartCount = this.UserHeartCount_HeartCount

		    netBuffer.Write(userHeartCount_HeartCount) //(Int32 source)

		    INSN_182FCD929:

		    if ( == 0)
                goto INSN_182FCDD75
            endif

		    System.Int32 length13 = netBuffer.Length

		    netBuffer.Write(length13) //(Int32 source)

		    System.Int32 length14 = netBuffer.Length

		    if (length14 <= 0)
                goto INSN_182FCDD75
            endif

		    T item6 = netBuffer.Item

		    netBuffer.Write()

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean10 = .TryAdd()

		    if (constant448 <= 40)
                goto INSN_182FCDB8A
            endif
		    System.Object[] local254 = new System.Object[4]
		    local254[0] = local254
		    local254[1] = local254
		    local254[2] = local258
		    local254[3] = local260

		    System.String string5 = System.String.Format("Synced Integer '(int)element.ZoneStartChunk.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local254) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string5) //(Object message)
		    ulong local264 = 0

		    INSN_182FCDB8A:
		    ulong local265 = 0

		    System.Int32 int325 = netBuffer.WriteRangedInteger(local265, 40, 40) //(Int32 min, Int32 max, Int32 value)

		    if (40 <= 40)
                goto INSN_182FCDD14
            endif
		    System.Object[] local267 = new System.Object[local265]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID
		    local267[0] = local267
		    local267[1] = local267
		    local267[2] = local267
		    local267[3] = 40

		    System.String string6 = System.String.Format("Synced Integer '(int)element.ZoneStartChunk.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local267) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string6) //(Object message)
		    ulong local272 = 0

		    INSN_182FCDD14:
		    ulong local273 = 0

		    System.Int32 int326 = netBuffer.WriteRangedInteger(local273, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    ulong local275 = 0
		    System.Int32 8 = 8

		    System.Int32 int327 = netBuffer.WriteRangedInteger(local275, 8, 40) //(Int32 min, Int32 max, Int32 value)
		    local239 += 1

		    System.Int32 length15 = netBuffer.Length

		    INSN_182FCDD75:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acihijhigic
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AllyPermission> buffer_AllyPermission, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction> buffer_QueuedWorkstationCraftAction, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer> buffer_RespawnPointOwnerBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_UnlockedWaypointElement> buffer_UnlockedWaypointElement, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_UserMapZoneElement> buffer_UserMapZoneElement)
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 18 = 18
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int64 local10 = 18
		ulong local11 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local8, local11, local10) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		if (local8 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.AchievementOwner_Entity = networkId
		        System.Int64 local35 = 144

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    endif
            

		    if (local8 == 0)
                goto INSN_182FCB7A3
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    System.Int64 local42 = 145

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    buffer_AllyPermission.Clear()
		    ulong local45 = 0

		    if (int32 <= 0)
                goto INSN_182FCB79E
            endif
		    ulong local47 = 0
		    System.Int32 3 = 3

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local47, 3) //(Int32 min, Int32 max)

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    System.Int64 local52 = 145

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int323 = networkId2.Add()
		    local45 += 1

		    INSN_182FCB79E:

		    INSN_182FCB7A3:

		    if ( == 0)
                goto INSN_182FCB7CD
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_182FCB7CD
            endif
		    ulong local59 = 0
		    System.Int32 2 = 2

		    System.Int32 int324 = netBuffer.ReadRangedInteger(local59, 2) //(Int32 min, Int32 max)
		    this.ClanRole_Value = int324

		    INSN_182FCB7CD:

		    if (int32 == 0)
                goto INSN_182FCB83B
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_182FCB83B
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Controller_Controlled = networkId3
		    System.Int64 local65 = 146

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182FCB83B:

		    if ( == 0)
                goto INSN_182FCB87C
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_182FCB87C
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CryptSelection_CryptSelectorNetworkId = networkId4

		    INSN_182FCB87C:

		    if ( == 0)
                goto INSN_182FCB8A9
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_182FCB8A9
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(boolean6) //(Boolean value)
		    this.Emoter_IsEmoting = modifiableBool

		    INSN_182FCB8A9:

		    if ( == 0)
                goto INSN_182FCB943
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_182FCB8FC
            endif

		    System.Int32 int325 = netBuffer.ReadInt32()
		    this.Experience_MaxLevel = int325

		    INSN_182FCB8FC:

		    System.Boolean boolean11 = netBuffer.ReadBoolean()
		    this.Experience_ShowHighlight = boolean11

		    if (boolean8 == False)
                goto INSN_182FCB91D
            endif

		    System.Int32 int326 = netBuffer.ReadInt32()
		    this.Experience_SpentProgressionPoints = int326

		    INSN_182FCB91D:

		    if (boolean9 == False)
                goto INSN_182FCB930
            endif

		    System.Int32 int327 = netBuffer.ReadInt32()
		    this.Experience_UnlockedWisdomPoints = int327

		    INSN_182FCB930:

		    if (boolean10 == False)
                goto INSN_182FCB943
            endif

		    System.Int32 int328 = netBuffer.ReadInt32()
		    this.Experience_Value = int328

		    INSN_182FCB943:

		    if ( == 0)
                goto INSN_182FCB9B4
            endif

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    if (boolean12 == False)
                goto INSN_182FCB9B4
            endif

		    ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.InputCommandDataProxy_CommandDataEntity = networkId5
		    System.Int64 local101 = 147

		    [instruction error - managed method being called is null]
		    ulong local104 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_182FCB9B4:
		    ulong local105 = 0

		    if ( == 0)
                goto INSN_182FCBA23
            endif

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    if (boolean13 == False)
                goto INSN_182FCBA23
            endif

		    ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.ProgressionMapper_ProgressionEntity = networkId6
		    System.Int64 local110 = 148

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182FCBA23:

		    if ( == 0)
                goto INSN_182FCBB09
            endif

		    System.Int32 int329 = netBuffer.ReadInt32()

		    networkId6.Clear()

		    if (int329 <= 0)
                goto INSN_182FCBB09
            endif
		    System.Int64 local115 = 2
		    ulong local116 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local116, 3600, local115) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)

		    System.Int32 int3210 = netBuffer.ReadInt32()
		    ulong local121 = 0
		    System.Int32 3 = 3

		    System.Int32 int3211 = netBuffer.ReadRangedInteger(local121, 3) //(Int32 min, Int32 max)

		    System.Int32 int3212 = networkId6.Add()

		    INSN_182FCBB09:

		    if ( == 0)
                goto INSN_182FCBC10
            endif

		    System.Int32 int3213 = netBuffer.ReadInt32()
		    System.Int64 local127 = 149

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()

		    if (int3213 <= 0)
                goto INSN_182FCBC10
            endif

		    ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    System.Int64 local132 = 149

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    System.Int32 int3214 = netBuffer.Add()
		    local105 += 1

		    INSN_182FCBC10:

		    if ( == 0)
                goto INSN_182FCBC3D
            endif

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    if (boolean14 == False)
                goto INSN_182FCBC3D
            endif

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean15) //(Boolean value)
		    this.Shapeshift_IsShapeshifted = modifiableBool2

		    INSN_182FCBC3D:

		    if ( == 0)
                goto INSN_182FCBCAD
            endif

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    if (boolean16 == False)
                goto INSN_182FCBCAD
            endif

		    ProjectM.Network.NetworkId networkId9 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId9
		    System.Int64 local148 = 150

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182FCBCAD:

		    if ( == 0)
                goto INSN_182FCBD8E
            endif

		    System.Int32 int3215 = netBuffer.ReadInt32()
		    System.Int64 local155 = 151
		    int3213 = int3215

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()
		    ulong local158 = 0

		    if (int3213 <= 0)
                goto INSN_182FCBD8E
            endif

		    ProjectM.Network.NetworkId networkId10 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    System.Int64 local162 = 151

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int3216 = .Add(networkId10) //(T elem)
		    local158 += 1

		    INSN_182FCBD8E:

		    if ( == 0)
                goto INSN_182FCBF07
            endif

		    System.Boolean boolean17 = netBuffer.ReadBoolean()

		    System.Boolean boolean18 = netBuffer.ReadBoolean()

		    System.Boolean boolean19 = netBuffer.ReadBoolean()

		    System.Boolean boolean20 = netBuffer.ReadBoolean()

		    System.Boolean boolean21 = netBuffer.ReadBoolean()

		    System.Boolean boolean22 = netBuffer.ReadBoolean()

		    if (boolean17 == False)
                goto INSN_182FCBE20
            endif

		    Unity.Collections.FixedString64 fixedString64 = netBuffer.ReadFixedString64()
		    this.User_CharacterName = constant169
		      = fixedString64.
		    this. = single
		    System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		    this.User_CharacterName.bytes.offset0016.byte0014 = byte0014
		    System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		    this.User_CharacterName.bytes.offset0032.byte0014 = byte00142

		    INSN_182FCBE20:

		    if (boolean18 == False)
                goto INSN_182FCBE36
            endif

		    System.Int32 int3217 = netBuffer.ReadInt32()
		    this.User_Generation = int3217

		    INSN_182FCBE36:

		    if (boolean19 == False)
                goto INSN_182FCBE4C
            endif

		    System.Int32 int3218 = netBuffer.ReadInt32()
		    this.User_Index = int3218

		    INSN_182FCBE4C:

		    System.Boolean boolean23 = netBuffer.ReadBoolean()
		    this.User_IsAdmin = boolean23

		    System.Boolean boolean24 = netBuffer.ReadBoolean()
		    this.User_IsConnected = boolean24

		    if (boolean20 == False)
                goto INSN_182FCBED1
            endif

		    ProjectM.Network.NetworkId networkId11 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.User_LocalCharacter = networkId11
		    System.Int64 local192 = 152

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182FCBED1:

		    System.UInt64 uInt64 = netBuffer.ReadUInt64()
		    this.User_PlatformId = uInt64

		    if ( == 0)
                goto INSN_182FCBF07
            endif
		    ulong local199 = 0
		    System.Int32 31 = 31

		    System.Int32 int3219 = netBuffer.ReadRangedInteger(local199, 31) //(Int32 min, Int32 max)
		    this.User_UserContent = int3219

		    INSN_182FCBF07:

		    if ( == 0)
                goto INSN_182FCC014
            endif

		    System.Boolean boolean25 = netBuffer.ReadBoolean()

		    System.Boolean boolean26 = netBuffer.ReadBoolean()

		    System.Boolean boolean27 = netBuffer.ReadBoolean()
		    boolean19 = boolean27

		    if (boolean25 == False)
                goto INSN_182FCBF88
            endif
		    ulong local207 = 0
		    ulong local208 = 0
		    System.Int32 2 = 2

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local208, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.UserHealth_MaxHealth = single2

		    INSN_182FCBF88:
		    ulong local210 = 0

		    if (boolean26 == False)
                goto INSN_182FCBFCF
            endif
		    System.Int64 local211 = 2
		    ulong local212 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local212, 100000, local211) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.UserHealth_Recovery = single3

		    INSN_182FCBFCF:

		    if (boolean19 == False)
                goto INSN_182FCC014
            endif
		    System.Int64 local214 = 2
		    ulong local215 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local215, 100000, local214) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.UserHealth_Value = single4

		    INSN_182FCC014:

		    if ( == 0)
                goto INSN_182FCC042
            endif

		    System.Boolean boolean28 = netBuffer.ReadBoolean()

		    if (boolean28 == False)
                goto INSN_182FCC042
            endif

		    System.Int32 int3220 = netBuffer.ReadInt32()
		    this.UserHeartCount_HeartCount = int3220

		    INSN_182FCC042:

		    if ( == 0)
                goto INSN_182FCC187
            endif

		    System.Int32 int3221 = netBuffer.ReadInt32()
		    System.Int64 local224 = 153

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()
		    ulong local227 = 0

		    if (int3221 <= 0)
                goto INSN_182FCC187
            endif

		    System.Boolean boolean29 = netBuffer.ReadBoolean()

		    ProjectM.Network.NetworkId networkId12 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    System.Int64 local233 = 153

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()
		    ulong local237 = 0
		    System.Int32 40 = 40

		    System.Int32 int3222 = netBuffer.ReadRangedInteger(local237, 40) //(Int32 min, Int32 max)
		    ulong local240 = 0
		    System.Int32 40 = 40

		    System.Int32 int3223 = netBuffer.ReadRangedInteger(local240, 40) //(Int32 min, Int32 max)
		    ulong local243 = 0
		    System.Int32 8 = 8

		    System.Int32 int3224 = netBuffer.ReadRangedInteger(local243, 8) //(Int32 min, Int32 max)

		    System.Int32 int3225 = netBuffer.Add(local243) //(T elem)
		    local227 += 1

		    INSN_182FCC187:
		    return



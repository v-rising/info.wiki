Type: SerializeReplaySnapshotSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.ReceivePacketSystem existingSystem = world.GetExistingSystem<ProjectM.Network.ReceivePacketSystem>()
		this._ReceivePacketSystem = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ReplayCreateSnapshotEvent>()
		local4[0] = componentType

		[instruction error - managed method being called is null]
		this._CreateSnapshotQuery = constant17

		base.RequireForUpdate()

		base.RequireSingletonForUpdate<ProjectM.Replays.ClientReplayRecorderEnabled>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	System.Void OnStartRunning()
		System.Int64 local1 = 1
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		System.Int64 local3 = 3
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<Unity.Entities.DestroyTag>()
		local4[2] = componentType3
		System.Int32 10 = 10

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(10, local4) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_183698E54
            endif
		endif
        
		local2[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._Query = constant35
		System.Collections.Generic.List`1<System.Type> list = new System.Collections.Generic.List`1<System.Type>()

		list..ctor()

		this.GetNetworkedComponents(list) //(List`1 types)
		System.Int32 _size = list._size
		System.Int32 4 = 4

		this..ctor(_size, 4) //(Int32 capacity, Allocator allocator)
		ulong local15 = 0
		this._NetworkedComponentLookup = constant35
		System.Int32 32 = 32
		System.Int32 _size2 = list._size

		if (local15 >= _size2)
            goto INSN_183698BF4
        endif
		ulong local17 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = list._items
		 local19 = _items[]

		System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex()

		.Add(typeIndex, local15) //(TKey key, TValue item)
		local15 += 1
		 += 8

		INSN_183698BF4:
		System.Int32 4 = 4

		..ctor(typeIndex, 4) //(Int32 capacity, Allocator allocator)
		System.Int64 local23 = 32
		this._NetworkedComponentSet = constant35
		System.Int32 _size3 = list._size

		if (local15 >= _size3)
            goto INSN_183698C82
        endif
		ulong local25 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = list._items
		 local27 = _items2[local23]

		System.Int32 typeIndex2 = Unity.Entities.TypeManager.GetTypeIndex()

		System.Boolean boolean = .Add(typeIndex2) //(T item)
		local15 += 1
		local23 += 8

		INSN_183698C82:

		..ctor()
		System.Int64 local34 = 32
		this._NetworkedComponentToTypeIndexLookup = constant35
		System.Int32 _size4 = list._size

		if (local15 >= _size4)
            goto INSN_183698D18
        endif
		ulong local36 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items3 = list._items
		 local38 = _items3[local34]

		System.Int32 typeIndex3 = Unity.Entities.TypeManager.GetTypeIndex()
		Unity.Collections.NativeArray`1<System.Int32> _NetworkedComponentToTypeIndexLookup = this._NetworkedComponentToTypeIndexLookup
		local15 += 1
		local34 += 8
		local15.m_value = typeIndex3
		local15 += 4

		INSN_183698D18:

		_NetworkedComponentToTypeIndexLookup..ctor()
		System.Int64 local45 = 32
		this._NetworkedComponentSizes = constant35
		System.Int32 _size5 = list._size

		if (local15 >= _size5)
            goto INSN_183698D96
        endif
		ulong local47 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items4 = list._items
		 local50 = _items4[local45]

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf()
		Unity.Collections.NativeArray`1<System.Int32> _NetworkedComponentSizes = this._NetworkedComponentSizes
		local15 += 1
		local45 += 8
		local15.m_value = int32
		local15 += 4

		INSN_183698D96:

		_NetworkedComponentSizes..ctor()
		this._NetBufferData = constant35

		_NetworkedComponentSizes..ctor()
		this._NetBufferLengthBits = constant35
		return
		throw new System.NullReferenceException()

		INSN_183698E54:



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	System.Void OnStopRunning()

		.Dispose()

		.Dispose()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	System.Void GetNetworkedComponents(System.Collections.Generic.List`1<System.Type> types)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'NetSnapshot' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle) //(T item)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Snapshot_AbilityGroupSlotBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle2) //(T item)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Snapshot_AbilityStateBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle3) //(T item)

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Snapshot_AchievementInProgressElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle4) //(T item)

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Snapshot_ActionBarSlotElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle5) //(T item)

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'Snapshot_ActiveServantMission' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle6) //(T item)

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'Snapshot_AllyPermission' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle7) //(T item)

		System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'Snapshot_BloodHuntBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle8) //(T item)

		System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'Snapshot_CastleBuildingAttachedChildrenBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle9) //(T item)

		System.Type typeFromHandle10 = System.Type.GetTypeFromHandle({'Snapshot_CastleBuildingAttachToParentsBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle10) //(T item)

		System.Type typeFromHandle11 = System.Type.GetTypeFromHandle({'Snapshot_FollowerBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle11) //(T item)

		System.Type typeFromHandle12 = System.Type.GetTypeFromHandle({'Snapshot_AbilityChargeCooldowns' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle12) //(T item)

		System.Type typeFromHandle13 = System.Type.GetTypeFromHandle({'Snapshot_Script_BloodKey_SenseCastle_Entry' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle13) //(T item)

		System.Type typeFromHandle14 = System.Type.GetTypeFromHandle({'Snapshot_InventoryBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle14) //(T item)

		System.Type typeFromHandle15 = System.Type.GetTypeFromHandle({'Snapshot_PerksBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle15) //(T item)

		System.Type typeFromHandle16 = System.Type.GetTypeFromHandle({'Snapshot_ProgressionBookBlueprintElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle16) //(T item)

		System.Type typeFromHandle17 = System.Type.GetTypeFromHandle({'Snapshot_ProgressionBookRecipeElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle17) //(T item)

		System.Type typeFromHandle18 = System.Type.GetTypeFromHandle({'Snapshot_ProgressionBookShapeshiftElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle18) //(T item)

		System.Type typeFromHandle19 = System.Type.GetTypeFromHandle({'Snapshot_ProgressionBookTechElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle19) //(T item)

		System.Type typeFromHandle20 = System.Type.GetTypeFromHandle({'Snapshot_PylonstationCastleClaimBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle20) //(T item)

		System.Type typeFromHandle21 = System.Type.GetTypeFromHandle({'Snapshot_PylonstationCastleDestroyBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle21) //(T item)

		System.Type typeFromHandle22 = System.Type.GetTypeFromHandle({'Snapshot_PylonstationUpgradesBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle22) //(T item)

		System.Type typeFromHandle23 = System.Type.GetTypeFromHandle({'Snapshot_QueuedWorkstationCraftAction' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle23) //(T item)

		System.Type typeFromHandle24 = System.Type.GetTypeFromHandle({'Snapshot_RefinementstationRecipesBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle24) //(T item)

		System.Type typeFromHandle25 = System.Type.GetTypeFromHandle({'Snapshot_ResearchBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle25) //(T item)

		System.Type typeFromHandle26 = System.Type.GetTypeFromHandle({'Snapshot_RespawnPointOwnerBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle26) //(T item)

		System.Type typeFromHandle27 = System.Type.GetTypeFromHandle({'Snapshot_Restricted_InventoryBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle27) //(T item)

		System.Type typeFromHandle28 = System.Type.GetTypeFromHandle({'Snapshot_SpawnedUnitsBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle28) //(T item)

		System.Type typeFromHandle29 = System.Type.GetTypeFromHandle({'Snapshot_TeamAllies' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle29) //(T item)

		System.Type typeFromHandle30 = System.Type.GetTypeFromHandle({'Snapshot_UnlockedWaypointElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle30) //(T item)

		System.Type typeFromHandle31 = System.Type.GetTypeFromHandle({'Snapshot_UnlockedVBlood' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle31) //(T item)

		System.Type typeFromHandle32 = System.Type.GetTypeFromHandle({'Snapshot_UserMapZoneElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		types.Add(typeFromHandle32) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	System.Void GetNetworkedComponentsExternal(System.Collections.Generic.List`1<System.Type> types)

		this.GetNetworkedComponents(types) //(List`1 types)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	System.Void OnUpdate()
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _CreateSnapshotQuery = this._CreateSnapshotQuery

		this.DestroyEntity(_CreateSnapshotQuery) //(EntityQuery entityQuery)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		this.CompleteAllJobs()
		ProjectM.Network.ReceivePacketSystem _ReceivePacketSystem = this._ReceivePacketSystem
		Unity.Collections.NativeHashMap`2<System.Int32,ProjectM.Network.NetworkId> _NetworkIndexToNetworkId = _ReceivePacketSystem._NetworkIndexToNetworkId
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> nativeArray = .CreateArchetypeChunkArray()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()

		Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> nativeArray3 = .ToComponentDataArray<ProjectM.PrefabGUID>()

		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> nativeArray4 = .ToComponentDataArray<ProjectM.Network.NetworkId>()

		Unity.Jobs.IJobExtensions.Run<ProjectM.Replays.SerializeReplaySnapshotChunksJob>()

		System.Int32 int32 = Stunlock.Network.NetUtility.BytesToHoldBits()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ReplayStoreSnapshotEvent>()
		local29[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ReplayStoreSnapshotEventBuffer>()
		local29[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ReplayScreenshotBuffer>()
		local29[2] = componentType3

		Unity.Entities.Entity entity = .CreateEntity(local29) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		this.SetComponentData<ProjectM.Replays.ReplayStoreSnapshotEvent>()
		ulong local37 = 0

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Replays.ReplayStoreSnapshotEventBuffer> buffer = .GetBuffer<ProjectM.Replays.ReplayStoreSnapshotEventBuffer>(local37) //(Entity entity)

		.ResizeUninitialized(int32) //(Int32 length)

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray5 = .AsNativeArray()
		Unity.Collections.NativeArray`1<System.Byte> _NetBufferData = this._NetBufferData

		Unity.Collections.NativeArray`1.Copy()
		ulong local46 = 0
		this._CurrentEventEntity = entity

		UnityEngine.Camera main = UnityEngine.Camera.main

		UnityEngine.GameObject gameObject = main.gameObject

		ProjectM.FrameRecorder orAdd = ProjectM.FrameRecorder.GetOrAdd(gameObject) //(GameObject gameObject)
		ulong local52 = 0
		ulong local53 = 0

		System.Int32 width = UnityEngine.Screen.width

		[instruction error - managed method being called is null]
		ulong local56 = 0

		System.Int32 height = UnityEngine.Screen.height
		width = height

		[instruction error - managed method being called is null]
		orAdd.Resolution.m_RefreshRate = local53
		System.Action`1<UnityEngine.Texture2D> action = new System.Action`1<UnityEngine.Texture2D>()

		action..ctor(this, {'HandleScreenshot' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		orAdd.OnFrameRecorded = action
		orAdd.RecordEveryFrame = False

		orAdd.RecordThisFrame()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	System.Void HandleScreenshot(UnityEngine.Texture2D texture)
		ulong local2 = 0
		ulong local3 = 0
		UnityEngine.RenderTexture renderTexture = new UnityEngine.RenderTexture()

		renderTexture..ctor()

		[instruction error - managed method being called is null]
		ulong local6 = 0

		UnityEngine.Graphics.Blit(texture, renderTexture) //(Texture source, RenderTexture dest)
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		texture2D..ctor(256, local6) //(Int32 width, Int32 height)
		ulong local9 = 0

		[instruction error - managed method being called is null]
		ulong local13 = 0
		ulong local14 = 0

		texture2D.ReadPixels(local9, local14, local13) //(Rect source, Int32 destX, Int32 destY)

		texture2D.Apply()
		ulong local17 = 0

		UnityEngine.RenderTexture.SetActive(local17) //(RenderTexture rt)

		renderTexture.Release()

		UnityEngine.Object.Destroy(renderTexture) //(Object obj)

		System.Byte[] byteArray = UnityEngine.ImageConversion.EncodeToJPG(texture2D) //(Texture2D tex)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Replays.ReplayScreenshotBuffer> buffer = .GetBuffer<ProjectM.Replays.ReplayScreenshotBuffer>()
		System.Int32 length = byteArray.Length

		.ResizeUninitialized(length) //(Int32 length)

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		System.Int32 length2 = byteArray.Length

		Unity.Collections.NativeArray`1.Copy()

		UnityEngine.Object.Destroy(texture) //(Object obj)

		UnityEngine.Object.Destroy(texture2D) //(Object obj)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	UnityEngine.Texture2D ResizeTexture(UnityEngine.Texture2D texture, System.Int32 x, System.Int32 y)
		UnityEngine.RenderTexture renderTexture = new UnityEngine.RenderTexture()
		x = y

		renderTexture..ctor(x, x, 24) //(Int32 width, Int32 height, Int32 depth)

		[instruction error - managed method being called is null]

		UnityEngine.Graphics.Blit(texture, renderTexture) //(Texture source, RenderTexture dest)
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		texture2D..ctor(x, y) //(Int32 width, Int32 height)
		ulong local10 = 0

		[instruction error - managed method being called is null]
		ulong local13 = 0
		ulong local15 = 0

		texture2D.ReadPixels(local10, local15, local13) //(Rect source, Int32 destX, Int32 destY)

		texture2D.Apply()
		ulong local18 = 0

		UnityEngine.RenderTexture.SetActive(local18) //(RenderTexture rt)

		renderTexture.Release()

		UnityEngine.Object.Destroy(renderTexture) //(Object obj)
		return texture2D
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	System.Void PrintNetBuffer(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local3 = 0
		ulong local4 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.Int32 int32 = netBuffer.ReadInt32()

		System.Int32 int322 = netBuffer.ReadInt32()
		System.Int32 1 = 1
		System.Int32 3 = 3

		..ctor(int32, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local12 = 0
		System.Int32 1 = 1
		System.Int32 3 = 3

		..ctor(int32, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local14 = 0
		System.Int32 1 = 1
		System.Int32 3 = 3

		..ctor(int32, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<Unity.Entities.Entity>(local3) //(NativeArray`1 nativeArray)

		System.Int32 int323 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Entities.Entity>()
		System.Int32 local18 = int323 * int32

		netBuffer.ReadBytes(unsafePtr, local18) //(Void* data, Int32 bytesToRead)

		System.Void* unsafePtr2 = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<ProjectM.PrefabGUID>(local12) //(NativeArray`1 nativeArray)

		System.Int32 int324 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ProjectM.PrefabGUID>()
		System.Int32 local22 = int324 * int32
		local18 = local22

		netBuffer.ReadBytes(unsafePtr2, local18) //(Void* data, Int32 bytesToRead)

		System.Void* unsafePtr3 = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<ProjectM.Network.NetworkId>(local14) //(NativeArray`1 nativeArray)

		System.Int32 int325 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ProjectM.Network.NetworkId>()
		System.Int32 local26 = int325 * int32
		local18 = local26

		netBuffer.ReadBytes(unsafePtr3, local18) //(Void* data, Int32 bytesToRead)
		int32 = local26
		local18 = local26

		System.String string = System.String.Format("Parsed netbuffer! Entity Count: {0} Chunk Count: {1}", int32, local18) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine("Entities:") //(String value)

		while (local4 < )

		    System.String string2 = System.String.Format("    {0}    {1}    {2}", local3, local3, local3) //(String format, Object arg0, Object arg1, Object arg2)

		    System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string2) //(String value)
		    local4 += 1
		endwhile
        

		if (local4 >= )
            goto INSN_183699CF5
        endif

		System.Int32 int326 = netBuffer.ReadInt32()

		System.Int32 int327 = netBuffer.ReadInt32()

		System.String string3 = System.String.Format("Chunk! Entities: {0} Component: {1}", int327, int327) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string3) //(String value)

		if (local4 >= int327)
            goto INSN_183699CE8
        endif

		System.Int32 int328 = netBuffer.ReadInt32()

		System.Int32 int329 = netBuffer.ReadInt32()
		int327 = int329

		System.Type type = Unity.Entities.TypeManager.GetType(local4) //(Int32 typeIndex)

		Unity.Assertions.Assert.AreEqual()
		System.Int64 local54 = 5
		System.Object[] local55 = new System.Object[5]

		System.String string4 = type.ToString()
		local55[0] = string4
		local55[1] = string4
		local55[2] = local57
		local55[3] = local57
		local55[4] = local57

		System.String string5 = System.String.Format("component: {0} networkedComponentIndex: {1}  componentTypeIndex: {2} componentSizeWritten: {3} componentSize: {4}", local55) //(String format, Object[] args)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string5) //(String value)

		System.Boolean isBuffer = Unity.Entities.TypeManager.IsBuffer(local4) //(Int32 typeIndex)

		if (isBuffer != False)
            goto INSN_183699C4E
        endif
		local4 += 1

		INSN_183699C4E:

		System.String string6 = System.String.Format("buffers: {0}", local4) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string6) //(String value)
		ulong local70 = 0

		while (local70 < int326)

		    System.Int32 int3210 = netBuffer.ReadInt32()
		    netBuffer.m_readPosition = int3210

		    System.String string7 = System.String.Format("    count: {0}", int3210) //(String format, Object arg0)

		    System.Text.StringBuilder stringBuilder8 = stringBuilder.AppendLine(string7) //(String value)
		    local70 += 1
		endwhile
        
		goto INSN_183699C3B
        
		local4 += 1

		INSN_183699CF5:

		System.String string8 = stringBuilder.ToString()

		UnityEngine.Debug.Log(string8) //(Object message)
		local4 += 1
		throw new System.MissingMethodException()

		if (int326 != 0)
            goto INSN_183699E5D
        endif

		if (local4 == 0)
            goto INSN_183699D89
        endif
		System.Int32 -1 = 4294967295

		if ( != 647)
            goto INSN_183699D89
        endif

		INSN_183699D89:
		throw new System.MissingMethodException()

		if (int326 != 0)
            goto INSN_183699E68
        endif

		if (local4 == 0)
            goto INSN_183699DCA
        endif
		System.Int32 -1 = 4294967295

		if ( != 647)
            goto INSN_183699DCA
        endif

		INSN_183699DCA:
		throw new System.MissingMethodException()

		if (int326 != 0)
            goto INSN_183699E73
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183699E5D:

		INSN_183699E68:

		INSN_183699E73:



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	System.Void SetupJob(ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob/JobParams& jobParams)

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>()
		  = bufferFromEntity.
		jobParams.GetSnapshot_Snapshot_AbilityGroupSlotBuffer = constant37
		jobParams. = 

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityStateBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityStateBuffer>()
		jobParams.GetSnapshot_Snapshot_AbilityStateBuffer = constant40
		  = bufferFromEntity2.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AchievementInProgressElement> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AchievementInProgressElement>()
		jobParams.GetSnapshot_Snapshot_AchievementInProgressElement = constant43
		  = bufferFromEntity3.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ActionBarSlotElement> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ActionBarSlotElement>()
		jobParams.GetSnapshot_Snapshot_ActionBarSlotElement = constant46
		  = bufferFromEntity4.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ActiveServantMission> bufferFromEntity5 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ActiveServantMission>()
		jobParams.GetSnapshot_Snapshot_ActiveServantMission = constant49
		  = bufferFromEntity5.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AllyPermission> bufferFromEntity6 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AllyPermission>()
		jobParams.GetSnapshot_Snapshot_AllyPermission = constant52
		  = bufferFromEntity6.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_BloodHuntBuffer> bufferFromEntity7 = .GetBufferFromEntity<ProjectM.Network.Snapshot_BloodHuntBuffer>()
		jobParams.GetSnapshot_Snapshot_BloodHuntBuffer = constant55
		  = bufferFromEntity7.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> bufferFromEntity8 = .GetBufferFromEntity<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		jobParams.GetSnapshot_Snapshot_CastleBuildingAttachedChildrenBuffer = constant58
		  = bufferFromEntity8.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> bufferFromEntity9 = .GetBufferFromEntity<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		jobParams.GetSnapshot_Snapshot_CastleBuildingAttachToParentsBuffer = constant61
		  = bufferFromEntity9.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_FollowerBuffer> bufferFromEntity10 = .GetBufferFromEntity<ProjectM.Network.Snapshot_FollowerBuffer>()
		jobParams.GetSnapshot_Snapshot_FollowerBuffer = constant64
		  = bufferFromEntity10.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_AbilityChargeCooldowns> bufferFromEntity11 = .GetBufferFromEntity<ProjectM.Network.Snapshot_AbilityChargeCooldowns>()
		jobParams.GetSnapshot_Snapshot_AbilityChargeCooldowns = constant67
		  = bufferFromEntity11.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_Script_BloodKey_SenseCastle_Entry> bufferFromEntity12 = .GetBufferFromEntity<ProjectM.Network.Snapshot_Script_BloodKey_SenseCastle_Entry>()
		jobParams.GetSnapshot_Snapshot_Script_BloodKey_SenseCastle_Entry = constant70
		  = bufferFromEntity12.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_InventoryBuffer> bufferFromEntity13 = .GetBufferFromEntity<ProjectM.Network.Snapshot_InventoryBuffer>()
		jobParams.GetSnapshot_Snapshot_InventoryBuffer = constant73
		  = bufferFromEntity13.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PerksBuffer> bufferFromEntity14 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PerksBuffer>()
		jobParams.GetSnapshot_Snapshot_PerksBuffer = constant76
		  = bufferFromEntity14.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement> bufferFromEntity15 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement>()
		jobParams.GetSnapshot_Snapshot_ProgressionBookBlueprintElement = constant78
		  = bufferFromEntity15.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookRecipeElement> bufferFromEntity16 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookRecipeElement>()
		jobParams.GetSnapshot_Snapshot_ProgressionBookRecipeElement = constant82
		  = bufferFromEntity16.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement> bufferFromEntity17 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement>()
		jobParams.GetSnapshot_Snapshot_ProgressionBookShapeshiftElement = constant85
		  = bufferFromEntity17.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ProgressionBookTechElement> bufferFromEntity18 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ProgressionBookTechElement>()
		jobParams.GetSnapshot_Snapshot_ProgressionBookTechElement = constant88
		  = bufferFromEntity18.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PylonstationCastleClaimBuffer> bufferFromEntity19 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PylonstationCastleClaimBuffer>()
		jobParams.GetSnapshot_Snapshot_PylonstationCastleClaimBuffer = constant91
		  = bufferFromEntity19.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PylonstationCastleDestroyBuffer> bufferFromEntity20 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PylonstationCastleDestroyBuffer>()
		jobParams.GetSnapshot_Snapshot_PylonstationCastleDestroyBuffer = constant94
		  = bufferFromEntity20.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_PylonstationUpgradesBuffer> bufferFromEntity21 = .GetBufferFromEntity<ProjectM.Network.Snapshot_PylonstationUpgradesBuffer>()
		jobParams.GetSnapshot_Snapshot_PylonstationUpgradesBuffer = constant97
		  = bufferFromEntity21.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction> bufferFromEntity22 = .GetBufferFromEntity<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction>()
		jobParams.GetSnapshot_Snapshot_QueuedWorkstationCraftAction = constant99
		  = bufferFromEntity22.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer> bufferFromEntity23 = .GetBufferFromEntity<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer>()
		jobParams.GetSnapshot_Snapshot_RefinementstationRecipesBuffer = constant103
		  = bufferFromEntity23.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_ResearchBuffer> bufferFromEntity24 = .GetBufferFromEntity<ProjectM.Network.Snapshot_ResearchBuffer>()
		jobParams.GetSnapshot_Snapshot_ResearchBuffer = constant106
		  = bufferFromEntity24.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer> bufferFromEntity25 = .GetBufferFromEntity<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer>()
		jobParams.GetSnapshot_Snapshot_RespawnPointOwnerBuffer = constant109
		  = bufferFromEntity25.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_Restricted_InventoryBuffer> bufferFromEntity26 = .GetBufferFromEntity<ProjectM.Network.Snapshot_Restricted_InventoryBuffer>()
		jobParams.GetSnapshot_Snapshot_Restricted_InventoryBuffer = constant112
		  = bufferFromEntity26.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_SpawnedUnitsBuffer> bufferFromEntity27 = .GetBufferFromEntity<ProjectM.Network.Snapshot_SpawnedUnitsBuffer>()
		jobParams.GetSnapshot_Snapshot_SpawnedUnitsBuffer = constant115
		  = bufferFromEntity27.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_TeamAllies> bufferFromEntity28 = .GetBufferFromEntity<ProjectM.Network.Snapshot_TeamAllies>()
		jobParams.GetSnapshot_Snapshot_TeamAllies = constant118
		  = bufferFromEntity28.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UnlockedWaypointElement> bufferFromEntity29 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UnlockedWaypointElement>()
		jobParams.GetSnapshot_Snapshot_UnlockedWaypointElement = constant121
		  = bufferFromEntity29.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UnlockedVBlood> bufferFromEntity30 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UnlockedVBlood>()
		jobParams.GetSnapshot_Snapshot_UnlockedVBlood = constant123
		  = bufferFromEntity30.
		jobParams. = constant37

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.Snapshot_UserMapZoneElement> bufferFromEntity31 = .GetBufferFromEntity<ProjectM.Network.Snapshot_UserMapZoneElement>()
		jobParams.GetSnapshot_Snapshot_UserMapZoneElement = constant127
		  = bufferFromEntity31.
		jobParams. = constant37
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	System.Void RunWeakRefJob(Unity.Collections.NativeArray`1<Unity.Entities.Entity> snapshotEntities, ProjectM.Network.WeakRefTracker& weakRefTracker)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkSnapshot> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.NetworkSnapshot>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.NetSnapshot> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.NetSnapshot>()
		  = bufferFromEntity.
		Unity.Collections.NativeMultiHashMap`2<ProjectM.Network.NetworkId,ProjectM.Network.WeakRefTracker/WeakRefId> references_ToNetworkId_FromWeakRef = weakRefTracker.References_ToNetworkId_FromWeakRef
		Unity.Collections.NativeQueue`1<ProjectM.Network.WeakRefTracker/NewEntityEntry> newEntities = weakRefTracker.NewEntities

		this.SetupJob()

		Unity.Jobs.IJobExtensions.Run<ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	static System.Void .cctor()
		ulong local0 = 0
		ulong local1 = 0
		System.Int32 constant8 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ScaleTexture", {'constant8' (constant value of type System.UInt16)}, local0, local1) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ulong local3 = 0
		ProjectM.Replays.SerializeReplaySnapshotSystem._ScaleTextureMarker = intPtr
		ulong local4 = 0
		System.Int32 constant12 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("EncodeTexture", {'constant12' (constant value of type System.UInt16)}, local4, local3) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ulong local6 = 0
		ProjectM.Replays.SerializeReplaySnapshotSystem._EncodeTextureMarker = intPtr2
		ulong local7 = 0
		System.Int32 constant16 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FinalizeMarker", {'constant16' (constant value of type System.UInt16)}, local7, local6) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ProjectM.Replays.SerializeReplaySnapshotSystem._FinalizeMarker = intPtr3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



Type: ClientReplayPlayerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.Replays.ClientReplayPlayerEnabled>()

		Unity.Entities.World world = base.World

		ProjectM.UI.ReplayHUDSystem existingSystem = world.GetExistingSystem<ProjectM.UI.ReplayHUDSystem>()
		this._ReplayHUDSystem = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ReplayJumpToSnapshotEvent>()
		local4[0] = componentType

		[instruction error - managed method being called is null]
		this._ReplayJumpToSnapshotEvent = constant18

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldFrame = constant22
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void OnStartRunning()
		Unity.Entities.Entity _PacketPrefab = this._PacketPrefab
		ulong local2 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (ComponentType[] != 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    System.Int64 local7 = 3
		    Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[3]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		    local8[0] = componentType

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceivedPacket>()
		    local8[1] = componentType2

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceivedPacketBuffer>()
		    local8[2] = componentType3

		    Unity.Entities.Entity entity = .CreateEntity(local8) //(ComponentType[] types)
		    this._PacketPrefab = entity
		endif
        

		ProjectM.Replays.ClientReplayPlayerEnabled singleton = .GetSingleton<ProjectM.Replays.ClientReplayPlayerEnabled>()
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.

		if (local8.Length != 2)
            goto INSN_183325E30
        endif

		if (local8.Length != 2)
            goto INSN_183325EA0
        endif

		this.PlayReplay()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void OnStopRunning()

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)
		    throw new System.MissingMethodException()
		endif
        

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void PlayReplay(Unity.Collections.FixedString512 filePath)
		  = filePath.
		this._FilePath = constant2
		this._FilePath = 
		this._FilePath = constant2
		this._FilePath = 
		this._FilePath = constant2
		this._FilePath = 
		this._FilePath = constant2
		this._FilePath = 
		ulong local3 = 0

		System.String saveFolder = ProjectM.Replays.ReplayUtilities.GetSaveFolder()

		System.String string = .ToString()

		System.String fullReplayPath = this.GetFullReplayPath(saveFolder, string) //(String replayFolder, String replayFileName)

		this.PlayReplayFile(fullReplayPath) //(String replayFullPath)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void PlayReplayFile(System.String replayFullPath)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = System.IO.File.Exists(replayFullPath) //(String path)

		if (boolean != False)

		    System.String string = System.String.Concat("Starting playback of replay: ", replayFullPath) //(String str0, String str1)

		    UnityEngine.Debug.Log(string) //(Object message)
		    System.Int32 3 = 3

		    System.IO.FileStream fileStream = System.IO.File.Open(replayFullPath, 3) //(String path, FileMode mode)
		    System.IO.BinaryReader binaryReader = new System.IO.BinaryReader()

		    binaryReader..ctor(fileStream) //(Stream input)

		    System.Boolean boolean2 = ProjectM.Replays.ReplayHeaders.TryReadHeader(binaryReader, local3) //(BinaryReader replayReader, V1& replayHeader)

		    if (boolean2 != False)
		        this._ReplayHeader = local3
		        this._ReplayHeader.HailMessage = local3

		        if ( == 0)

		            UnityEngine.Debug.LogWarning("Replay was not completely written during recording. Might not be fully written so errors will most likely occur during playback.") //(Object message)
		        endif
                
		        this._EventIndex = local2
		        ulong local17 = 0

		        this.SetReplayTime(local17) //(Double newTime)
		        ulong local18 = 0
		        ProjectM.Replays.ClientReplayPlayerSystem/EventData[] local19 = new ProjectM.Replays.ClientReplayPlayerSystem/EventData[local18]
		        this._Events = local19
		        ulong local20 = 0
		        ProjectM.Replays.ClientReplayPlayerSystem/EventData[] local21 = new ProjectM.Replays.ClientReplayPlayerSystem/EventData[local20]
		        this._InputEvents = local21
		        this._IsPlayingReplay = True
		        this._IsGameDataLoaded = False
		        this._LastTime = local2
		        System.Collections.Generic.List`1<ProjectM.Replays.ClientReplayPlayerSystem/EventData> list = new System.Collections.Generic.List`1<ProjectM.Replays.ClientReplayPlayerSystem/EventData>()
		        System.Int64 local25 = 0x34BC0

		        list..ctor(local25) //(Int32 capacity)
		        System.Collections.Generic.List`1<ProjectM.Replays.ClientReplayPlayerSystem/EventData> list2 = new System.Collections.Generic.List`1<ProjectM.Replays.ClientReplayPlayerSystem/EventData>()
		        System.Int64 local27 = 0x34BC0

		        list2..ctor(local27) //(Int32 capacity)
		        System.Collections.Generic.List`1<ProjectM.Replays.ReplayHeaders/V1/Snapshot> list3 = new System.Collections.Generic.List`1<ProjectM.Replays.ReplayHeaders/V1/Snapshot>()
		        System.Int64 local29 = 720

		        list3..ctor(local29) //(Int32 capacity)
		        System.Collections.Generic.List`1<ProjectM.UI.ReplayHUDSystem/Screenshot> list4 = new System.Collections.Generic.List`1<ProjectM.UI.ReplayHUDSystem/Screenshot>()
		        System.Int64 local31 = 720

		        list4..ctor(local31) //(Int32 capacity)

		        System.IO.Stream baseStream = binaryReader.BaseStream

		        System.Int64 length = baseStream.Length

		        System.Boolean boolean3 = this.ReadEvent(binaryReader, length, local3) //(BinaryReader replayReader, Int32 length, EventData& eventData)

		        if (boolean3 == False)
                    goto INSN_183326AF1
                endif

		        if (local3 == 1)
                    goto INSN_183326BA6
                endif

		        if (local3 == 2)
                    goto INSN_1833269FA
                endif

		        if (local3 != 3)
                    goto INSN_183326BFA
                endif
		        UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()
		        ulong local37 = 0
		        ulong local38 = 0

		        texture2D..ctor(local38, local37) //(Int32 width, Int32 height)

		        System.Boolean boolean4 = UnityEngine.ImageConversion.LoadImage()
		        ProjectM.UI.ReplayHUDSystem/Screenshot screenshot = new ProjectM.UI.ReplayHUDSystem/Screenshot()

		        screenshot..ctor()
		        screenshot.Texture = texture2D

		        list4.Add(screenshot) //(T item)

		        INSN_1833269FA:
		        System.Int32 _size = list3._size

		        System.IO.Stream baseStream2 = binaryReader.BaseStream

		        System.Int64 position = baseStream2.Position

		        list3.Add()

		        System.String string2 = System.String.Format("Read to many snapshots in replay! length = {0}", position) //(String format, Object arg0)

		        UnityEngine.Debug.LogError(string2) //(Object message)

		        INSN_183326AF1:

		        ProjectM.Replays.ClientReplayPlayerSystem/EventData[] eventDataArray = list.ToArray()
		        this._Events = eventDataArray

		        ProjectM.Replays.ClientReplayPlayerSystem/EventData[] eventDataArray2 = list2.ToArray()
		        this._InputEvents = eventDataArray2

		        ProjectM.Replays.ReplayHeaders/V1/Snapshot[] snapshotArray = list3.ToArray()
		        this._Snapshots = snapshotArray
		        ProjectM.Replays.ClientReplayPlayerSystem/EventData[] _Events = this._Events
		        System.Int32 length2 = _Events.Length

		        if (length2 == 0)
                    goto INSN_18332717B
                endif

		        INSN_183326BA6:
		        System.Int32 _size2 = list2._size

		        list2.Add(local3) //(T item)

		        INSN_183326BFA:
		        System.Int32 _size3 = list._size

		        list.Add(local3) //(T item)
		        string2 += 1

		        System.String string3 = System.String.Format("Read to many events in replay! length = {0}", _size3) //(String format, Object arg0)
		         += constant136

		        [instruction error - managed method being called is null]

		        this.SetReplayTime(local3) //(Double newTime)
		        ProjectM.UI.ReplayHUDSystem _ReplayHUDSystem = this._ReplayHUDSystem
		        ProjectM.UI.ReplayHUDSystem/ReplayPlayerData replayPlayerData = new ProjectM.UI.ReplayHUDSystem/ReplayPlayerData()

		        replayPlayerData..ctor()

		        ProjectM.UI.ReplayHUDSystem/Screenshot[] screenshotArray = list4.ToArray()
		        replayPlayerData.Screenshots = screenshotArray

		        _ReplayHUDSystem.Reset(replayPlayerData) //(ReplayPlayerData data)
		        this._IsReplayLoaded = True

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        System.Int64 local67 = 1
		        Unity.Entities.ComponentType[] local68 = new Unity.Entities.ComponentType[1]

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.StatusChangedEvent>()
		        local68[0] = componentType

		        Unity.Entities.Entity entity = .CreateEntity(local68) //(ComponentType[] types)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        .SetComponentData<ProjectM.Network.StatusChangedEvent>()
		        Unity.Collections.NativeArray`1<System.Byte> hailMessage = this._ReplayHeader.HailMessage
		        System.Int32 hailMessagePositionBits = this._ReplayHeader.HailMessagePositionBits
		        System.Int32 hailMessageLengthBits = this._ReplayHeader.HailMessageLengthBits

		        ..ctor(hailMessage, hailMessageLengthBits, hailMessagePositionBits) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.Network.NetworkUtilities.SetupHailMessage(entityManager3, local3) //(EntityManager entityManager, NetBufferIn& netBufferIn)

		        System.Boolean isEmpty = .IsEmpty

		        if (isEmpty == False)
                    goto INSN_183326F44
                endif
		        ulong local83 = 0

		        ..ctor(local83) //(T value)
		        ulong local84 = 0

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager
		        System.Int64 local87 = 1
		        Unity.Entities.ComponentType[] local88 = new Unity.Entities.ComponentType[1]

		        Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ReplayJumpToSnapshotEvent>()
		        local88[0] = componentType2

		        Unity.Entities.Entity entity2 = .CreateEntity(local88) //(ComponentType[] types)

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        .SetComponentData<ProjectM.Replays.ReplayJumpToSnapshotEvent>(entity2, local2) //(Entity entity, T componentData)

		        INSN_183326F44:
		        System.Int64 local94 = 6
		        System.Object[] local95 = new System.Object[6]

		        System.IO.Stream baseStream3 = binaryReader.BaseStream

		        System.Int64 length3 = baseStream3.Length
		        local95[0] = length3
		        local95[1] = local98
		        local95[2] = local99
		        local95[3] = local100
		        local95[4] = local100
		        local95[5] = local100

		        System.String string4 = System.String.Format("Replay loaded. Replay Size: {0} Events: {1} InputEvents: {2} Snapshots: {3} _StartBaseTime: {4} _ReplayLength: {5}", local95) //(String format, Object[] args)

		        UnityEngine.Debug.Log(string4) //(Object message)

		        INSN_18332717B:

		        UnityEngine.Debug.LogError("Didn't read any events from the replay file.") //(Object message)
		    else

		        System.String string5 = System.String.Concat("Could not read header in replay file '", replayFullPath, "'!") //(String str0, String str1, String str2)

		        UnityEngine.Debug.LogError(string5) //(Object message)

		        System.String string6 = System.String.Format()

		        UnityEngine.Debug.LogError(string6) //(Object message)
		    endif
            

		    if (binaryReader == 0)
                goto INSN_1833272C8
            endif

		    INSN_1833272C8:

		    if (local2 != 0)
                goto INSN_18332746E
            endif
		else

		    System.String string7 = System.String.Concat("ReplayPlayer error. Replay file '", replayFullPath, "' does not exist!") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string7) //(Object message)

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    .DestroyEntity(singletonEntity) //(Entity entity)
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18332746E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void SetReplayTime(System.Double newTime)
		ProjectM.Replays.ReplayHeaders/V1/Snapshot[] _Snapshots = this._Snapshots
		ulong local3 = 0

		if (_Snapshots != 0)
		    System.Int32 length = _Snapshots.Length

		    while (local3 < length)

		        if (local3 <= length)
		            local3 += 1
		        endwhile
                

		        ProjectM.Replays.ClientReplayPlayerEnabled singleton = .GetSingleton<ProjectM.Replays.ClientReplayPlayerEnabled>()
		          = singleton.
		          = singleton.
		          = singleton.
		          = singleton.
		          = singleton.
		          = singleton.
		          = singleton.

		        if (local3 != length)
                    goto INSN_1833281F1
                endif

		        if (local3 != length)
                    goto INSN_183328290
                endif

		        .SetSingleton<ProjectM.Replays.ClientReplayPlayerEnabled>()
		        return
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Boolean InitializePlayback(ProjectM.Replays.ReplayHeaders/V1 replayHeader)
		Unity.Collections.NativeArray`1<System.Byte> hailMessage = replayHeader.HailMessage
		this._ReplayHeader = constant6
		this._ReplayHeader.HailMessage = hailMessage

		if ( == 0)

		    UnityEngine.Debug.LogWarning("Replay was not completely written during recording. Might not be fully written so errors will most likely occur during playback.") //(Object message)
		endif
        
		ulong local4 = 0
		ulong local6 = 0
		this._EventIndex = local4

		this.SetReplayTime(local6) //(Double newTime)
		ulong local7 = 0
		ProjectM.Replays.ClientReplayPlayerSystem/EventData[] local8 = new ProjectM.Replays.ClientReplayPlayerSystem/EventData[local7]
		this._Events = local8
		ulong local9 = 0
		ProjectM.Replays.ClientReplayPlayerSystem/EventData[] local10 = new ProjectM.Replays.ClientReplayPlayerSystem/EventData[local9]
		this._InputEvents = local10
		this._IsPlayingReplay = True
		this._IsGameDataLoaded = local4
		this._LastTime = local4
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Boolean ReadEvent(System.IO.BinaryReader replayReader, System.Int32 length, ProjectM.Replays.ClientReplayPlayerSystem/EventData& eventData)
		ulong local5 = 0
		eventData.Type = local5
		eventData.StartTime = local5
		eventData.Delta = local5
		eventData.Data = local5

		System.IO.Stream baseStream = replayReader.BaseStream

		System.Int64 position = baseStream.Position

		if (position < length)

		    System.Byte byte = replayReader.ReadByte()
		    eventData.Type = byte

		    System.Double double = ProjectM.BinaryReaderExtensions.ReadFloat64(replayReader) //(BinaryReader reader)

		    System.Single single = ProjectM.BinaryReaderExtensions.ReadFloat32(replayReader) //(BinaryReader reader)
		    eventData.Delta = single

		    System.Int32 int32 = replayReader.ReadInt32()
		    eventData.Bits = int32
		    ulong local14 = 0
		    eventData.Data = local14

		    System.Int32 int322 = Stunlock.Network.NetUtility.BytesToHoldBits(int32) //(Int32 numBits)

		    System.Byte[] byteArray = replayReader.ReadBytes(int322) //(Int32 count)
		    eventData.Data = byteArray
		    return True

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		ulong local20 = 0
		return local20
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.String GetFullReplayPath(System.String replayFolder, System.String replayFileName)

		[instruction error - managed method being called is null]

		if (".clientreplay" != 0)

		    System.Boolean boolean = System.IO.Directory.Exists(replayFolder) //(String path)

		    if (boolean != False)
		        System.IO.DirectoryInfo directoryInfo = new System.IO.DirectoryInfo()

		        directoryInfo..ctor(replayFolder) //(String path)

		        System.IO.FileInfo[] files = directoryInfo.GetFiles()
		        System.Func`2<System.IO.FileInfo,System.DateTime> <>9__30_0 = ProjectM.Replays.ClientReplayPlayerSystem/<>c.<>9__30_0

		        if (<>9__30_0 == 0)
		            ProjectM.Replays.ClientReplayPlayerSystem/<>c <>c = ProjectM.Replays.ClientReplayPlayerSystem/<>c.<>9
		            System.Func`2<System.IO.FileInfo,System.DateTime> func = new System.Func`2<System.IO.FileInfo,System.DateTime>()

		            func..ctor(<>c, {'<GetFullReplayPath>b__30_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 8
		            ProjectM.Replays.ClientReplayPlayerSystem/<>c.<>9 = func
		        endif
                

		        System.Linq.IOrderedEnumerable`1<System.IO.FileInfo> iOrderedEnumerable = System.Linq.Enumerable.OrderByDescending<System.IO.FileInfo, System.DateTime>(files, <>9__30_0) //(IEnumerable`1 source, Func`2 keySelector)

		        System.IO.FileInfo fileInfo = System.Linq.Enumerable.FirstOrDefault<System.IO.FileInfo>(iOrderedEnumerable) //(IEnumerable`1 source)

		        if (fileInfo == 0)
                    goto INSN_1833250D0
                endif

		        System.String fullName = fileInfo.FullName
		    endif
            

		    System.Boolean boolean2 = System.IO.File.Exists(replayFileName) //(String path)

		    if (boolean2 != False)
                goto INSN_18332519C
            endif

		    System.Boolean boolean3 = System.IO.Path.HasExtension(replayFileName) //(String path)

		    if (boolean3 != False)
                goto INSN_183325141
            endif

		    System.String string = System.IO.Path.ChangeExtension(replayFileName, ".clientreplay") //(String path, String extension)

		    INSN_183325141:

		    System.Boolean isPathRooted = System.IO.Path.IsPathRooted(string) //(String path)

		    if (isPathRooted != False)
                goto INSN_18332519C
            endif

		    System.String string2 = System.IO.Path.Combine(replayFolder, string) //(String path1, String path2)

		    INSN_18332519C:
		    return string2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void OnUpdate()

		ProjectM.Replays.ClientReplayPlayerEnabled singleton = .GetSingleton<ProjectM.Replays.ClientReplayPlayerEnabled>()
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.

		System.Boolean boolean = .Equals()

		if (boolean == False)

		    if (boolean == False)

		        this.PlayReplay()
		    endif
            

		    if (this._IsReplayLoaded == False)
                goto INSN_1833262C6
            endif
		    ulong local6 = 0

		    if (this._IsGameDataLoaded == local6)
                goto INSN_183326343
            endif

		    this.HandleJumpToSnapshot()

		    if (this._IsPlayingReplay == False)
                goto INSN_1833262C6
            endif

		    Unity.Core.TimeData time = base.Time
		    System.Single deltaTime = time.DeltaTime

		    System.Single single = UnityEngine.Mathf.Clamp01(deltaTime) //(Single value)
		    ulong local12 = 0

		    this.SetReplayTime(local12) //(Double newTime)
		    ProjectM.Replays.ClientReplayPlayerSystem/EventData[] _Events = this._Events
		    System.Int32 length = _Events.Length

		    if (this._EventIndex >= length)
                goto INSN_1833262D7
            endif

		    ProjectM.WorldFrame singleton2 = .GetSingleton()
		    this._CurrentFrame = singleton2

		    this.ReadEvents(local12) //(Double time)

		    INSN_1833262C6:
		    return

		    INSN_1833262D7:

		    UnityEngine.Debug.Log("End of replay reached.") //(Object message)
		    . = 0
		    return

		    INSN_183326343:

		    Unity.Entities.World world = .World

		    ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		    System.Boolean isInitialized = existingSystem.IsInitialized()

		    if (isInitialized == False)
                goto INSN_1833262C6
            endif
		    . = 1
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void HandleJumpToSnapshot()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
		    System.Boolean _HasPerformedSnapshotJump = this._HasPerformedSnapshotJump
		    this._HasPerformedSnapshotJump = True

		    base.CompleteDependency()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Replays.ReplayJumpToSnapshotEvent> nativeArray = .ToComponentDataArray<ProjectM.Replays.ReplayJumpToSnapshotEvent>()

		    while (local2 < )

		        if (_HasPerformedSnapshotJump != False)
                    goto INSN_1833257C6
                endif

		        if (local9 == 0)

		            if (local1 == 0)

		                if ( != local1)

		                    System.Double value = .Value
		                else

		                    System.Single value2 = .Value
		                    ulong local14 = 0

		                    System.Single single = Unity.Mathematics.math.clamp(value2, local14, 1) //(Single x, Single a, Single b)
		                endif
                        
		                ProjectM.Replays.ReplayHeaders/V1/Snapshot[] _Snapshots = this._Snapshots

		                if (local2 >= _Snapshots.Length)
                            goto INSN_1833254B2
                        endif

		                if (local2 > _Snapshots.Length)
                            goto INSN_1833254B2
                        endif
		                local2 += 1
		            endwhile
                    
		            goto INSN_18332589A
                    

		            System.Int32 value3 = .Value

		            INSN_1833254B2:
		            ProjectM.Replays.ReplayHeaders/V1/Snapshot[] _Snapshots2 = this._Snapshots
		            System.Int32 length = _Snapshots2.Length

		            if (value3 >= length)
                        goto INSN_18332576E
                    endif
		            ProjectM.Replays.ClientReplayPlayerSystem/EventData[] _Events = this._Events
		            ProjectM.Replays.ReplayHeaders/V1/Snapshot local22 = _Snapshots2[value3]
		             += _Events

		            if ( != 2)
                        goto INSN_1833256F2
                    endif

		            this.SetReplayTime(local14) //(Double newTime)
		            ProjectM.Replays.ReplayHeaders/V1/Snapshot local24 = _Snapshots2[value3]
		            this._EventIndex = local24
		            ProjectM.Replays.ReplayHeaders/V1/Snapshot local25 = _Snapshots2[value3]
		            this._InputEventIndex = local25
		            this._IsPlayingReplay = True
		            ulong local26 = 0

		            if (get_Value != 0)
                        goto INSN_183325574
                    endif

		            INSN_183325574:

		            ..ctor()

		            System.Boolean isCreated = .IsCreated

		            if (isCreated != False)
                        goto INSN_1833255ED
                    endif

		            INSN_1833255ED:

		            System.String string = System.String.Format("Jump in replay to snapshot: {0} SnapshotSize: {1} Time: {2}", local26, local29, local29) //(String format, Object arg0, Object arg1, Object arg2)

		            UnityEngine.Debug.Log(string) //(Object message)

		            System.Boolean isCreated2 = .IsCreated

		            if (isCreated2 == False)
                        goto INSN_1833256E2
                    endif
		            ulong local33 = 0

		            ..ctor(local26, local29, local33) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)

		            this.DeserializeReplaySnapshot(local1) //(NetBufferIn netBuffer)

		            INSN_1833256E2:
		            local2 += 1
		        endwhile
                
		        goto INSN_1833257FA
                
		        _HasPerformedSnapshotJump = isCreated2

		        System.String string2 = System.String.Format("Jumped ({0}) to eventIndex ({1}) that wasn't of ReplaySnapshot type!", _HasPerformedSnapshotJump, isCreated2) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string2) //(Object message)

		        INSN_18332576E:

		        System.String string3 = System.String.Format("Tried to jump to a replay snapshot ({0}) outside of replay! Time: {1}", string2, string2) //(String format, Object arg0, Object arg1)

		        INSN_1833257C6:

		        UnityEngine.Debug.LogError("Already did a snapshot jump this replay session. We need to recreate the client world to make sure that we have cleaned everything up.") //(Object message)
		        local2 += 1

		        INSN_1833257FA:

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        Unity.Entities.EntityQuery _ReplayJumpToSnapshotEvent = this._ReplayJumpToSnapshotEvent

		        .DestroyEntity(_ReplayJumpToSnapshotEvent) //(EntityQuery entityQuery)
		        throw new System.MissingMethodException()

		        if (local46 != 0)
                    goto INSN_1833258CD
                endif
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()

		    INSN_18332589A:
		    throw new System.NullReferenceException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1833258CD:



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void ReadEvents(System.Double time)
		ulong local2 = 0
		ulong local3 = 0
		ulong local6 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandBufferElement> buffer = .GetBuffer<ProjectM.Network.InputCommandBufferElement>()
		    ulong local13 = 0
		    ulong local14 = 0
		    System.Single deltaTime = this._PartialInputCommand.DeltaTime

		    if (local3 != 0)

		        if (local3 != 0)
		            System.Int32 2 = 2

		            if (local3 == 0)

		                System.Double startTime = .StartTime

		                if ( > local13)
                            goto INSN_183327A6B
                        endif

		                INSN_183327A6B:

		                if (local14 <= local13)
                            goto INSN_183327AF1
                        endif

		                System.String string = System.String.Format("partOfCommand: command.DeltaTime is negative! DeltaTime: {0}", local22) //(String format, Object arg0)

		                UnityEngine.Debug.LogError(string) //(Object message)

		                INSN_183327AF1:
		                System.Int64 local27 = 2
		                System.Int32 m_stringLength = string.m_stringLength
		                string. = constant42
		                  = string.
		                string. = m_stringLength
		                  = string.
		                string. = constant42
		                  = string.
		                string. = m_stringLength
		                  = string.
		                string. = constant42
		                  = string.
		                string. = m_stringLength
		                  = string.
		                string. = constant42
		                string. = m_stringLength
		                System.Int32 m_stringLength2 = string.m_stringLength
		                string. = constant43
		                  = string.
		                string.m_stringLength = m_stringLength2
		                string. = constant43

		                System.Int32 int32 = .Add(local27) //(T elem)
		            endif
                    
		            ProjectM.Replays.ClientReplayPlayerSystem/EventData[] _InputEvents = this._InputEvents
		            System.Int32 _InputEventIndex = this._InputEventIndex

		            while (_InputEventIndex < _InputEvents.Length)
		                System.Int32 local33 = _InputEventIndex + 1
		                this._InputEventIndex = local33
		                ProjectM.Replays.ClientReplayPlayerSystem/EventData local34 = _InputEvents[_InputEventIndex]
		                ulong local35 = 0
		                System.Int32 2 = 2

		                ..ctor()
		                ProjectM.Replays.ClientReplayPlayerSystem/EventData local36 = _InputEvents[_InputEventIndex]

		                ..ctor()
		                ulong local38 = 0

		                ProjectM.Network.InputCommandBufferElement.DeserializeReplay(local35, local38) //(NetBufferIn& netBuffer, InputCommandBufferElement& command)

		                System.Double startTime2 = .StartTime

		                if (_InputEventIndex > _InputEvents.Length)

		                    UnityEngine.Debug.LogError("Command.StartTime is larger than current time. This should not happen and will cause stuttering movement.") //(Object message)
		                endif
                        
		                this._PartialInputCommand = startTime2
		                this._PartialInputCommand = time
		                this._PartialInputCommand = startTime2
		                this._PartialInputCommand = time
		                this._PartialInputCommand = startTime2
		                this._PartialInputCommand = time
		                this._PartialInputCommand = startTime2
		                this._PartialInputCommand = time
		                this._PartialInputCommand = startTime2
		                this._PartialInputCommand = time
		                this._PartialInputCommand = startTime2

		                System.Double startTime3 = .StartTime
		                ulong local49 = 0

		                if (local14 <= local49)
                            goto INSN_183327E15
                        endif

		                System.String string2 = System.String.Format()

		                UnityEngine.Debug.LogError(string2) //(Object message)

		                INSN_183327E15:
		                System.Int64 local53 = 2
		                System.Int32 m_stringLength3 = string2.m_stringLength
		                string2. = constant66
		                  = string2.
		                string2. = m_stringLength3
		                  = string2.
		                string2. = constant66
		                  = string2.
		                string2. = m_stringLength3
		                  = string2.
		                string2. = constant66
		                  = string2.
		                string2. = m_stringLength3
		                  = string2.
		                string2. = constant66
		                string2. = m_stringLength3
		                System.Int32 m_stringLength4 = string2.m_stringLength
		                string2. = constant67
		                  = string2.
		                string2.m_stringLength = m_stringLength4
		                string2. = constant67

		                System.Int32 int322 = .Add(local53) //(T elem)
		                ProjectM.Replays.ClientReplayPlayerSystem/EventData[] _InputEvents2 = this._InputEvents
		            endwhile
                    
		            ProjectM.Replays.ClientReplayPlayerSystem/EventData[] _Events = this._Events
		            System.Int32 _EventIndex = this._EventIndex

		            if (_EventIndex < _Events.Length)
		                _EventIndex += 1
		                _EventIndex += _Events

		                [instruction error - managed method being called is null]
		                ProjectM.Replays.ClientReplayPlayerSystem/EventData[] _Events2 = this._Events
		                System.Int32 _EventIndex2 = this._EventIndex
		                System.Int32 local64 = _EventIndex2 + 1
		                local64 += _Events2
		                System.Int32 local65 = _EventIndex2 + 1
		                this._EventIndex = local65

		                if (constant74 == 0)

		                    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		                    Unity.Entities.Entity _PacketPrefab = this._PacketPrefab

		                    Unity.Entities.Entity entity = .Instantiate(_PacketPrefab) //(Entity srcEntity)
		                      = local64.

		                    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                    .SetComponentData<ProjectM.Network.ReceivedPacket>(entity, local35) //(Entity entity, T componentData)

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.Network.ReceivedPacketBuffer> buffer2 = this.GetBuffer<ProjectM.Network.ReceivedPacketBuffer>()
		                      = local64.

		                    this..ctor()

		                    Unity.Collections.NativeArray`1<ProjectM.Network.ReceivedPacketBuffer> nativeArray = this.Reinterpret<ProjectM.Network.ReceivedPacketBuffer>()

		                    this.AddRange()
		                else

		                    if (local65 > 2)

		                        System.String string3 = System.String.Format("ClientReplay error. Unknown replay type: {0}", local79) //(String format, Object arg0)

		                        UnityEngine.Debug.LogError(string3) //(Object message)
		                    endif
                            
		                    ProjectM.Replays.ClientReplayPlayerSystem/EventData[] _Events3 = this._Events

		                    if (_Events3 == 0)
		                    endwhile
                            
		                    goto INSN_1833280D2
                            
		                else
		                    return
		                endif
                        
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void ReachedEndOfReplay()

		UnityEngine.Debug.Log("End of replay reached.") //(Object message)
		this._IsPlayingReplay = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void DeserializeReplaySnapshot(Stunlock.Network.NetBufferIn netBuffer)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.World world = base.World

		ProjectM.Network.ReceivePacketSystem existingSystem = world.GetExistingSystem<ProjectM.Network.ReceivePacketSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.Network.CopySnapshotsToEntitiesSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Network.CopySnapshotsToEntitiesSystem>()

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem3._PrefabGuidToEntityMap

		Unity.Entities.World world4 = base.World

		ProjectM.Replays.SerializeReplaySnapshotSystem existingSystem4 = world4.GetExistingSystem<ProjectM.Replays.SerializeReplaySnapshotSystem>()

		Unity.Entities.World world5 = base.World

		ProjectM.Network.NetworkIdSystem existingSystem5 = world5.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()
		ProjectM.Network.WeakRefTracker _WeakRefTracker = existingSystem._WeakRefTracker
		Unity.Collections.NativeMultiHashMap`2<ProjectM.Network.NetworkId,ProjectM.Network.WeakRefTracker/WeakRefId> references_ToNetworkId_FromWeakRef = existingSystem._WeakRefTracker.References_ToNetworkId_FromWeakRef
		Unity.Collections.NativeQueue`1<ProjectM.Network.WeakRefTracker/NewEntityEntry> newEntities = existingSystem._WeakRefTracker.NewEntities
		Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> _CopySnapshotsFromTheseEntities = existingSystem2._CopySnapshotsFromTheseEntities
		Unity.Collections.NativeHashMap`2<System.Int32,ProjectM.Network.NetworkId> _NetworkIndexToNetworkId = existingSystem._NetworkIndexToNetworkId
		System.Collections.Generic.List`1<System.Type> list = new System.Collections.Generic.List`1<System.Type>()

		list..ctor()

		existingSystem4.GetNetworkedComponentsExternal(list) //(List`1 types)
		System.Int32 1 = 1
		System.Int32 2 = 2
		System.Int32 _size = list._size

		..ctor(_size, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		System.Int32 32 = 32
		System.Int32 _size2 = list._size

		if (local3 < _size2)
		    ulong local33 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = list._items
		     local35 = _items[]

		    System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex()
		    local3.m_value = typeIndex
		    local3 += 1
		     += 8
		    local3 += 4
		endif
        

		.Complete()

		System.Int32 int32 = netBuffer.ReadInt32()

		System.Int32 int322 = netBuffer.ReadInt32()

		..ctor()
		ulong local45 = 0

		..ctor()
		ulong local48 = 0

		..ctor()

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<Unity.Entities.Entity>(local2) //(NativeArray`1 nativeArray)

		System.Int32 int323 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Entities.Entity>()
		System.Int32 local53 = int323 * int32

		netBuffer.ReadBytes(unsafePtr, local53) //(Void* data, Int32 bytesToRead)

		System.Void* unsafePtr2 = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<ProjectM.PrefabGUID>(local45) //(NativeArray`1 nativeArray)

		System.Int32 int324 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ProjectM.PrefabGUID>()
		System.Int32 local57 = int324 * int32
		local53 = local57

		netBuffer.ReadBytes(unsafePtr2, local53) //(Void* data, Int32 bytesToRead)

		System.Void* unsafePtr3 = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<ProjectM.Network.NetworkId>(local48) //(NativeArray`1 nativeArray)

		System.Int32 int325 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ProjectM.Network.NetworkId>()
		System.Int32 local61 = int325 * int32
		local53 = local61

		netBuffer.ReadBytes(unsafePtr3, local53) //(Void* data, Int32 bytesToRead)
		ulong local63 = 0

		..ctor()

		while (local3 < )

		    Unity.Entities.Entity item = .Item

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    Unity.Entities.Entity entity = .Instantiate(item) //(Entity srcEntity)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean = .AddComponentData<ProjectM.Network.NetworkId>(entity, local48) //(Entity entity, T componentData)

		    .set_Item(local48, entity) //(TKey key, TValue value)

		    ProjectM.Network.NetworkSnapshot component = .GetComponent<ProjectM.Network.NetworkSnapshot>(entity) //(Entity entity)

		    .CreateEntity()
		    local63.m_value = entity
		    local3 += 1
		endwhile
        

		System.Void* unsafePtr4 = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<ProjectM.Network.NetworkId>()

		if (local3 >= )
            goto INSN_183324CB4
        endif

		System.Int32 int326 = netBuffer.ReadInt32()

		System.Int32 int327 = netBuffer.ReadInt32()

		if (local3 >= int327)
            goto INSN_183324CA6
        endif

		System.Int32 int328 = netBuffer.ReadInt32()

		System.Int32 int329 = netBuffer.ReadInt32()

		System.Type type = Unity.Entities.TypeManager.GetType()

		Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo()
		System.Int32 writeGroupStartIndex = typeInfo.WriteGroupStartIndex
		System.Boolean local92 = int329 == typeInfo

		Unity.Assertions.Assert.IsTrue(local92) //(Boolean condition)

		System.Boolean isBuffer = Unity.Entities.TypeManager.IsBuffer()

		if (isBuffer != False)
            goto INSN_183324BE2
        endif

		if (local3 >= isBuffer)
            goto INSN_183324C8E
        endif

		System.Int32 positionInBytes = netBuffer.PositionInBytes
		int326 = positionInBytes

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		UnsafeEntityManagerUtility.SetComponentDataRaw()
		local3 += 1

		INSN_183324BE2:

		while (local3 < int326)
		    System.Int32 0 = 0

		    System.Int32 int3210 = netBuffer.ReadInt32()

		    System.Int32 positionInBytes2 = netBuffer.PositionInBytes
		    int326 = positionInBytes2

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    UnsafeEntityManagerUtility.SetBufferDataRaw()
		    local3 += 1
		endwhile
        
		goto INSN_183324C91
        

		INSN_183324C91:
		local3 += 1
		ulong local110 = 0

		INSN_183324CA6:
		 += int326
		local3 += 1

		INSN_183324CB4:

		.Clear()

		System.Int32 int3211 = netBuffer.ReadInt32()
		int326 = int3211

		while (local110 < int326)

		    System.Int32 int3212 = netBuffer.ReadInt32()

		    System.Byte byte = netBuffer.ReadByte()

		    .set_Item(int3212, int3212) //(TKey key, TValue value)
		    local110 += 1
		endwhile
        

		existingSystem4.RunWeakRefJob(local63, _WeakRefTracker) //(NativeArray`1 snapshotEntities, WeakRefTracker& weakRefTracker)

		while (local110 < )

		    System.Boolean boolean2 = .Add(local63) //(T item)
		    local110 += 1
		endwhile
        
		throw new System.MissingMethodException()
		local3 += 1
		throw new System.MissingMethodException()

		if (int3212 != 0)
            goto INSN_183324E7F
        endif

		if (local3 == 0)
            goto INSN_183324DFC
        endif
		System.Int32 -1 = 4294967295

		if ( != 1013)
            goto INSN_183324DFC
        endif

		INSN_183324DFC:
		throw new System.MissingMethodException()

		if (int3212 != 0)
            goto INSN_183324E8A
        endif

		if (local3 == 0)
            goto INSN_183324E39
        endif
		System.Int32 -1 = 4294967295

		if ( != 1013)
            goto INSN_183324E39
        endif

		INSN_183324E39:
		throw new System.MissingMethodException()

		if (int3212 != 0)
            goto INSN_183324E95
        endif
		return
		throw new System.NullReferenceException()

		INSN_183324E7F:

		INSN_183324E8A:

		INSN_183324E95:



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayPlayerSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ClientReplayPlayerEnabled>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ClientReplayPlayerEnabled_0 = constant14
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Replays.ClientReplayPlayerEnabled>()
		local5[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ClientReplayPlayerEnabled_1 = constant21
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local8[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_2 = constant27
		return
		throw new System.NullReferenceException()



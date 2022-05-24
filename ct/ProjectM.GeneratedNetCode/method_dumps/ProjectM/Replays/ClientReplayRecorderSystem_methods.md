Type: ClientReplayRecorderSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.Replays.ClientReplayRecorderEnabled>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void OnStartRunning()
		this._NumOfSnapshots = 0

		Unity.Core.TimeData time = base.Time
		ulong local3 = 0
		this._RecordingStartTime = constant1

		System.String saveFolder = ProjectM.Replays.ReplayUtilities.GetSaveFolder()

		this.CreateReplayFile(saveFolder) //(String replayFolderFullPath)
		System.Int32 10 = 10

		ProjectM.Replays.ClientReplayRecorderSystem.RemoveOldReplays(saveFolder, 10) //(String replayFolderFullPath, Int32 maxNumOfReplays)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void StartRecording()
		this._NumOfSnapshots = 0

		Unity.Core.TimeData time = base.Time
		ulong local3 = 0
		this._RecordingStartTime = constant1

		System.String saveFolder = ProjectM.Replays.ReplayUtilities.GetSaveFolder()

		this.CreateReplayFile(saveFolder) //(String replayFolderFullPath)
		System.Int32 10 = 10

		ProjectM.Replays.ClientReplayRecorderSystem.RemoveOldReplays(saveFolder, 10) //(String replayFolderFullPath, Int32 maxNumOfReplays)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void OnStopRunning()

		this.StopRecording()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void StopRecording()

		if (this._State == 3)
		    this.ReplayHeader.CompletelyRecorded = True
		    ProjectM.Replays.ReplayHeaders/V1 replayHeader = this.ReplayHeader
		    Unity.Collections.NativeArray`1<System.Byte> hailMessage = this.ReplayHeader.HailMessage

		    this.RewriteReplayHeader(replayHeader) //(V1 replayHeader)
		endif
        
		this._State = 0

		System.Boolean isCreated = .IsCreated

		if (isCreated == False)
            goto INSN_18332A6DE
        endif
		throw new System.MissingMethodException()

		INSN_18332A6DE:
		ulong local7 = 0
		this.ReplayHeader = local7
		this.ReplayHeader.CompletelyRecorded = local7
		this.ReplayHeader.HailMessage = local7
		this.ReplayHeader.HailMessage.m_Length = local7
		this.ReplayHeader.HailMessagePositionBits = local7
		System.IO.StreamWriter _StreamWriter = this._StreamWriter

		if (_StreamWriter == 0)
            goto INSN_18332A743
        endif

		_StreamWriter.Close()
		System.IO.StreamWriter _StreamWriter2 = this._StreamWriter

		_StreamWriter2.Dispose()
		this._StreamWriter = 0

		INSN_18332A743:
		System.IO.BinaryWriter _ReplayWriter = this._ReplayWriter

		if (_ReplayWriter == 0)
            goto INSN_18332A76F
        endif

		_ReplayWriter.Close()
		this._ReplayWriter = 0

		INSN_18332A76F:

		UnityEngine.Debug.Log("Recording replay done!") //(Object message)

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void RewriteReplayHeader(ProjectM.Replays.ReplayHeaders/V1 replayHeader)
		System.IO.BinaryWriter _ReplayWriter = this._ReplayWriter
		ulong local4 = 0
		ulong local5 = 0

		System.Int64 int64 = _ReplayWriter.Seek(local5, local4) //(Int32 offset, SeekOrigin origin)
		Unity.Collections.NativeArray`1<System.Byte> hailMessage = replayHeader.HailMessage
		System.IO.BinaryWriter _ReplayWriter2 = this._ReplayWriter

		ProjectM.Replays.ReplayHeaders.WriteReplayHeader()
		System.IO.BinaryWriter _ReplayWriter3 = this._ReplayWriter
		ulong local12 = 0
		System.Int32 2 = 2

		System.Int64 int642 = _ReplayWriter3.Seek(local12, 2) //(Int32 offset, SeekOrigin origin)

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void CreateReplayFile(System.String replayFolderFullPath)
		ulong local5 = 0

		ProjectM.Replays.ClientReplayRecorderEnabled singleton = .GetSingleton<ProjectM.Replays.ClientReplayRecorderEnabled>()
		System.Int64 local7 = 4
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.

		System.String string = .ToString()

		[instruction error - managed method being called is null]

		if (string != 0)
		    ulong local10 = 0

		    System.DateTime utcNow = System.DateTime.UtcNow

		    System.String string2 = .ToString("yyMMdd-HHmmss") //(String format)
		endif
        
		this._CurrentReplayFileName = string

		Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		  = fixedString512.

		.SetSingleton<ProjectM.Replays.ClientReplayRecorderEnabled>()

		System.String string3 = System.IO.Path.Combine(replayFolderFullPath, string) //(String path1, String path2)

		System.String string4 = System.String.Concat(string3, ".clientreplay") //(String str0, String str1)

		System.String string5 = System.String.Concat("Recording client replay ", string4, " started!") //(String str0, String str1, String str2)

		UnityEngine.Debug.Log(string5) //(Object message)

		System.Boolean boolean = System.IO.File.Exists(string4) //(String path)

		if (boolean == False)
            goto INSN_1833287B0
        endif

		System.IO.File.Delete(string4) //(String path)

		System.String string6 = System.String.Format()

		UnityEngine.Debug.LogError(string6) //(Object message)

		INSN_1833287B0:

		System.String directoryName = System.IO.Path.GetDirectoryName(string4) //(String path)

		System.Boolean boolean2 = System.IO.Directory.Exists()

		if (boolean2 != False)
            goto INSN_1833287F3
        endif

		System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(directoryName) //(String path)

		INSN_1833287F3:

		System.IO.StreamWriter streamWriter = System.IO.File.CreateText(string4) //(String path)

		System.Boolean boolean3 = string4.Equals()
		System.IO.BinaryWriter binaryWriter = new System.IO.BinaryWriter()

		binaryWriter..ctor()
		. = 1

		ProjectM.Replays.ReplayHeaders/V1 v1 = ProjectM.Replays.ReplayHeaders.CreateInitialReplayHeader()
		Unity.Collections.NativeArray`1<System.Byte> hailMessage = v1.HailMessage

		ProjectM.Replays.ReplayHeaders.WriteReplayHeader()

		System.String string7 = System.String.Format()

		UnityEngine.Debug.LogError(string7) //(Object message)

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		.DestroyEntity(singletonEntity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void WriteInitialReplayHeader()

		ProjectM.Replays.ReplayHeaders/V1 v1 = ProjectM.Replays.ReplayHeaders.CreateInitialReplayHeader()
		System.IO.BinaryWriter _ReplayWriter = this._ReplayWriter
		this.ReplayHeader = constant3
		Unity.Collections.NativeArray`1<System.Byte> hailMessage = v1.HailMessage
		this.ReplayHeader.HailMessage = hailMessage
		Unity.Collections.NativeArray`1<System.Byte> hailMessage2 = v1.HailMessage

		ProjectM.Replays.ReplayHeaders.WriteReplayHeader()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	static System.Void RemoveOldReplays(System.String replayFolderFullPath, System.Int32 maxNumOfReplays)
		. = 18446744073709551614
		ulong local2 = 0
		ProjectM.Replays.ClientReplayRecorderSystem/<>c__DisplayClass22_0 enumeratorInstance = new ProjectM.Replays.ClientReplayRecorderSystem/<>c__DisplayClass22_0()

		enumeratorInstance..ctor()
		System.IO.DirectoryInfo directoryInfo = new System.IO.DirectoryInfo()

		directoryInfo..ctor(replayFolderFullPath) //(String path)
		System.Text.RegularExpressions.Regex regex = new System.Text.RegularExpressions.Regex()

		regex..ctor("[0-9]{6}-[0-9]{6}\.clientreplay") //(String pattern)
		enumeratorInstance.regex = regex

		System.IO.FileInfo[] files = directoryInfo.GetFiles()
		System.Func`2<System.IO.FileInfo,System.Boolean> func = new System.Func`2<System.IO.FileInfo,System.Boolean>()

		func..ctor(enumeratorInstance, {'<RemoveOldReplays>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Collections.Generic.IEnumerable`1<System.IO.FileInfo> iEnumerable = System.Linq.Enumerable.Where<System.IO.FileInfo>(files, func) //(IEnumerable`1 source, Func`2 predicate)

		System.Int32 int32 = System.Linq.Enumerable.Count<System.IO.FileInfo>(iEnumerable) //(IEnumerable`1 source)
		int32 -= maxNumOfReplays
		System.Func`2<System.IO.FileInfo,System.DateTime> <>9__22_1 = ProjectM.Replays.ClientReplayRecorderSystem/<>c.<>9__22_1

		if (<>9__22_1 == 0)
		    ProjectM.Replays.ClientReplayRecorderSystem/<>c <>c = ProjectM.Replays.ClientReplayRecorderSystem/<>c.<>9
		    System.Func`2<System.IO.FileInfo,System.DateTime> func2 = new System.Func`2<System.IO.FileInfo,System.DateTime>()

		    func2..ctor(<>c, {'<RemoveOldReplays>b__22_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.Replays.ClientReplayRecorderSystem/<>c.<>9 = func2
		endif
        

		System.Linq.IOrderedEnumerable`1<System.IO.FileInfo> iOrderedEnumerable = System.Linq.Enumerable.OrderBy<System.IO.FileInfo, System.DateTime>(iEnumerable, <>9__22_1) //(IEnumerable`1 source, Func`2 keySelector)

		System.Collections.Generic.IEnumerable`1<System.IO.FileInfo> iEnumerable2 = System.Linq.Enumerable.Take<System.IO.FileInfo>(iOrderedEnumerable, int32) //(IEnumerable`1 source, Int32 count)

		if (local2 >= local19)
            goto INSN_18332A04B
        endif
		local2 += local2

		if (local2 == local19)
            goto INSN_18332A163
        endif
		local2 += 1

		INSN_18332A04B:
		  = local2.

		if (local2 < local21)
		    local2 += local2
		    local2 += 1
		endif
        
		  = local2.

		if (local2 == 0)
            goto INSN_18332A261
        endif

		if (local2 >= local23)
            goto INSN_18332A11B
        endif
		local2 += local2

		if (local2 == local23)
            goto INSN_18332A197
        endif
		local2 += 1

		INSN_18332A11B:
		  = local2.

		System.Boolean boolean = local2.System.IConvertible.ToBoolean()
		ulong local26 = 0

		System.IO.File.Delete()
		endwhile
    
		goto INSN_18332A334
    
		local26 += local26
		boolean += constant63
		local26 += local26
		boolean += constant63

		INSN_18332A197:
		local26 += local26
		boolean += constant63

		System.Boolean boolean2 = local2.System.IConvertible.ToBoolean()

		System.String string = System.String.Format("RemoveOldReplays error when trying to delete replay {0}. Exception: {1}", boolean2, local2) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_18332A261:

		if (local2 == 0)
        goto INSN_18332A291
    endif

		INSN_18332A291:

		if (local2 != 0)
        goto INSN_18332A33A
    endif

		System.String string2 = System.String.Format()

		UnityEngine.Debug.LogError(string2) //(Object message)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18332A334:
		throw new System.NullReferenceException()

		INSN_18332A33A:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void CloseStreams()
		System.IO.StreamWriter _StreamWriter = this._StreamWriter

		if (_StreamWriter != 0)

		    _StreamWriter.Close()
		    System.IO.StreamWriter _StreamWriter2 = this._StreamWriter

		    _StreamWriter2.Dispose()
		    this._StreamWriter = 0
		endif
        
		System.IO.BinaryWriter _ReplayWriter = this._ReplayWriter

		if (_ReplayWriter == 0)
            goto INSN_1833283A5
        endif

		_ReplayWriter.Close()
		this._ReplayWriter = 0

		INSN_1833283A5:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void SetTime(System.Double baseTime)
		System.Double _Time = this._Time
		this._LastTime = _Time

		ProjectM.Replays.ClientReplayRecorderEnabled singleton = .GetSingleton<ProjectM.Replays.ClientReplayRecorderEnabled>()
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		System.Int32 _NumOfSnapshots = this._NumOfSnapshots

		.SetSingleton<ProjectM.Replays.ClientReplayRecorderEnabled>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void OnUpdate()
		ulong local3 = 0

		ProjectM.Replays.ClientReplayRecorderEnabled singleton = .GetSingleton<ProjectM.Replays.ClientReplayRecorderEnabled>()
		System.Int64 local5 = 4
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.

		Unity.Collections.FixedString32 fixedString32 = Unity.Collections.FixedString32.op_Implicit()
		  = fixedString32.

		System.Boolean boolean = Unity.Collections.FixedString512.op_Inequality()

		if (boolean == False)

		    if (this._ReplayWriter != 0)

		        Unity.Core.TimeData time = base.Time
		        System.Double _Time = this._Time
		        this._LastTime = _Time

		        ProjectM.Replays.ClientReplayRecorderEnabled singleton2 = .GetSingleton<ProjectM.Replays.ClientReplayRecorderEnabled>()
		          = singleton2.
		          = singleton2.
		          = singleton2.
		          = singleton2.
		          = singleton2.
		          = singleton2.
		          = singleton2.
		        System.Int32 _NumOfSnapshots = this._NumOfSnapshots
		        _NumOfSnapshots. = constant24
		        _NumOfSnapshots. = 
		        _NumOfSnapshots. = constant24
		        _NumOfSnapshots. = 
		        _NumOfSnapshots. = constant24
		        _NumOfSnapshots. = 
		        _NumOfSnapshots. = constant24
		        _NumOfSnapshots. = 
		        _NumOfSnapshots.m_value = constant24

		        .SetSingleton<ProjectM.Replays.ClientReplayRecorderEnabled>()

		        this.HandleHailMessage()

		        if (this._State != 1)

		            if (this._State > 1)

		                Unity.Entities.EntityManager entityManager = base.EntityManager
		                System.UInt32 local20 = local5 + 1
		                Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[local20]

		                Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ReplayCreateSnapshotEvent>()
		                local21[0] = componentType

		                Unity.Entities.Entity entity = .CreateEntity(local21) //(ComponentType[] types)

		                Unity.Core.TimeData time2 = base.Time
		            endif
                    

		            this.RecordSnapshot()

		            if (this._State == 2)
                        goto INSN_183329885
                    endif

		            this.RecordInputCommand()

		            this.RecordDataReceived()

		            if (this._State <= 2)
                        goto INSN_183329885
                    endif

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		            .DestroyEntity(singletonEntity) //(Entity entity)
		        endif
                
		    endif
            
		    return
		endif
        

		this.StopRecording()
		this._NumOfSnapshots = 0

		Unity.Core.TimeData time3 = base.Time
		this._RecordingStartTime = constant37
		ulong local38 = 0

		System.String saveFolder = ProjectM.Replays.ReplayUtilities.GetSaveFolder()

		this.CreateReplayFile(saveFolder) //(String replayFolderFullPath)
		System.Int32 10 = 10

		ProjectM.Replays.ClientReplayRecorderSystem.RemoveOldReplays(saveFolder, 10) //(String replayFolderFullPath, Int32 maxNumOfReplays)
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void HandleHailMessage()
		System.Int32 88 = 88
		ulong local3 = 0

		if (this._State == 1)

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)
		        this._State = 2
		        ProjectM.Replays.ReplayHeaders/V1 replayHeader = this.ReplayHeader
		        Unity.Collections.NativeArray`1<System.Byte> hailMessage = this.ReplayHeader.HailMessage

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        System.Int32 88 = 88

		        .ScheduleTimeInitialize()

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>HandleHailMessage_LambdaJob0_entityQuery = this.<>HandleHailMessage_LambdaJob0_entityQuery
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>HandleHailMessage_LambdaJob0_profilerMarker = this.<>HandleHailMessage_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0>()

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (constant21 != 0)
                    goto INSN_183328B5B
                endif

		        .WriteToDisplayClass()
		    endif
            
		    return

		    INSN_183328B5B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void RecordSnapshot()
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
		    this._State = 3

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local8 = 0

		    .ScheduleTimeInitialize(this) //(ClientReplayRecorderSystem componentSystem)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>RecordSnapshot_LambdaJob0_entityQuery = this.<>RecordSnapshot_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>RecordSnapshot_LambdaJob0_profilerMarker = this.<>RecordSnapshot_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0>(local8, <>RecordSnapshot_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		    if (constant14 != 0)
                goto INSN_183329D26
            endif

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity(<>RecordSnapshot_LambdaJob0_entityQuery) //(EntityQuery entityQuery)
		endif
        
		return

		INSN_183329D26:



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void RecordInputCommand()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		.ScheduleTimeInitialize(this) //(ClientReplayRecorderSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>RecordInputCommand_LambdaJob0_entityQuery = this.<>RecordInputCommand_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordInputCommand_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>RecordInputCommand_LambdaJob0_profilerMarker = this.<>RecordInputCommand_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordInputCommand_LambdaJob0>(local5, <>RecordInputCommand_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant12 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void RecordDataReceived()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		.ScheduleTimeInitialize(this) //(ClientReplayRecorderSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>RecordDataReceived_LambdaJob0_entityQuery = this.<>RecordDataReceived_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordDataReceived_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>RecordDataReceived_LambdaJob0_profilerMarker = this.<>RecordDataReceived_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordDataReceived_LambdaJob0>(local5, <>RecordDataReceived_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant12 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void WriteEvent(ProjectM.Replays.ClientReplayEventType eventType, Unity.Collections.NativeArray`1<System.Byte> data)

		this.WriteEvent()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void WriteEvent(ProjectM.Replays.ClientReplayEventType eventType, System.Int32 lengthBits, Unity.Collections.NativeArray`1<System.Byte> data)
		System.Int32 local4 = eventType.value__

		if (constant1 == 0)
		endif
        

		if (local4 != 2)
            goto INSN_18332B30F
        endif

		INSN_18332B30F:
		System.IO.BinaryWriter _ReplayWriter = this._ReplayWriter

		_ReplayWriter.Write(local4) //(Byte value)
		System.IO.BinaryWriter _ReplayWriter2 = this._ReplayWriter

		ProjectM.BinaryWriterExtensions.WriteFloat64(_ReplayWriter2, local4) //(BinaryWriter writer, Double value)
		System.IO.BinaryWriter _ReplayWriter3 = this._ReplayWriter

		ProjectM.BinaryWriterExtensions.WriteFloat32(_ReplayWriter3, local4) //(BinaryWriter writer, Single value)
		System.IO.BinaryWriter _ReplayWriter4 = this._ReplayWriter
		local4 = lengthBits

		_ReplayWriter4.Write(local4) //(Int32 value)

		if (lengthBits <= 0)
            goto INSN_18332B3D7
        endif

		System.Boolean isCreated = data.IsCreated

		if (isCreated == False)
            goto INSN_18332B3D7
        endif
		System.IO.BinaryWriter _ReplayWriter5 = this._ReplayWriter

		System.Byte[] byteArray = data.ToArray()

		System.Int32 int32 = Stunlock.Network.NetUtility.BytesToHoldBits(lengthBits) //(Int32 numBits)
		ulong local16 = 0

		_ReplayWriter5.Write(byteArray, local16, int32) //(Byte[] buffer, Int32 index, Int32 count)

		INSN_18332B3D7:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void <RecordSnapshot>b__27_0(Unity.Entities.DynamicBuffer`1<ProjectM.Replays.ReplayStoreSnapshotEventBuffer>& replaySnapshotEventBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Replays.ReplayScreenshotBuffer>& replayScreenshotBuffer, ProjectM.Replays.ReplayStoreSnapshotEvent& replaySnapshotEvent)
		ulong local4 = 0

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		ulong local8 = 0
		System.Int32 2 = 2

		this.WriteEvent()

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer2 = .Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()
		System.Int32 3 = 3

		this.WriteEvent()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void <RecordInputCommand>b__28_0(Unity.Entities.Entity localUserEntity, ProjectM.Network.LocalUser& localUser)
		ulong local3 = 0
		ulong local6 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.HasComponent<Unity.Entities.Disabled>(localUserEntity) //(Entity entity)

		if (boolean == False)
		    ulong local10 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandBufferElement> buffer = .GetBuffer<ProjectM.Network.InputCommandBufferElement>(local10) //(Entity entity)

		    System.Int32 length = .Length

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (boolean == False)
		        System.Int64 local17 = 1
		          = .
		        System.UInt32 local19 = local17 + 1
		          = .
		        ulong local20 = 0

		        ..ctor()
		        ulong local23 = 0

		        ..ctor(local20, local23) //(NativeArray`1 buffer, Int32 bitsOffset)

		        ProjectM.Network.InputCommandBufferElement.SerializeReplay(local6, local20) //(NetBufferOut& netBufferOut, InputCommandBufferElement& command)

		        this.WriteEvent()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void <RecordDataReceived>b__29_0(Unity.Entities.DynamicBuffer`1<ProjectM.Network.ReceivedPacketBuffer> packetBuffer, ProjectM.Network.ReceivedPacket& receivedPacket)
		ulong local4 = 0

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		Unity.Collections.NativeArray`1<System.Byte> nativeArray2 = .Reinterpret<System.Byte>()

		this.WriteEvent()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.HailMessage>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.HailMessageBuffer>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>HandleHailMessage_LambdaJob0_entityQuery = constant43
		this._HailMessageQuery = constant44
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local11 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local11, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local12 = 0
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 constant50 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleHailMessage_LambdaJob0", {'constant50' (constant value of type System.UInt16)}, local12, local14) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleHailMessage_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local16 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local16[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Replays.ReplayStoreSnapshotEventBuffer>()
		local19[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Replays.ReplayScreenshotBuffer>()
		local19[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ReplayStoreSnapshotEvent>()
		local19[2] = componentType5
		entityQueryDesc2.All = local19

		[instruction error - managed method being called is null]
		this.<>RecordSnapshot_LambdaJob0_entityQuery = constant74
		this._ReplaySnapshotEvent = constant75
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local26 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local26, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local27 = 0
		ulong local28 = 0
		System.Int32 constant81 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RecordSnapshot_LambdaJob0", {'constant81' (constant value of type System.UInt16)}, local27, local28) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RecordSnapshot_LambdaJob0_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local30 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local30[0] = entityQueryDesc3
		Unity.Entities.ComponentType[] local33 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local33[0] = componentType6
		entityQueryDesc3.All = local33

		[instruction error - managed method being called is null]
		this.<>RecordInputCommand_LambdaJob0_entityQuery = constant99
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local38 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local38, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordInputCommand_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local39 = 0
		ulong local40 = 0
		System.Int32 constant105 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RecordInputCommand_LambdaJob0", {'constant105' (constant value of type System.UInt16)}, local39, local40) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RecordInputCommand_LambdaJob0_profilerMarker = intPtr3
		Unity.Entities.EntityQueryDesc[] local42 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local42[0] = entityQueryDesc4
		Unity.Entities.ComponentType[] local45 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.ReceivedPacketBuffer>()
		local45[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceivedPacket>()
		local45[1] = componentType8
		entityQueryDesc4.All = local45

		[instruction error - managed method being called is null]
		this.<>RecordDataReceived_LambdaJob0_entityQuery = constant126
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local51 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local51, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordDataReceived_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local52 = 0
		ulong local53 = 0
		System.Int32 constant132 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RecordDataReceived_LambdaJob0", {'constant132' (constant value of type System.UInt16)}, local52, local53) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RecordDataReceived_LambdaJob0_profilerMarker = intPtr4
		Unity.Entities.ComponentType[] local55 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ClientReplayRecorderEnabled>()
		local55[0] = componentType9

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ClientReplayRecorderEnabled_3 = constant139
		Unity.Entities.ComponentType[] local58 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Replays.ClientReplayRecorderEnabled>()
		local58[0] = componentType10

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ClientReplayRecorderEnabled_4 = constant147
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleHailMessage_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.HailMessage>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.HailMessageBuffer>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRecordSnapshot_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Replays.ReplayStoreSnapshotEventBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Replays.ReplayScreenshotBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ReplayStoreSnapshotEvent>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRecordInputCommand_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRecordDataReceived_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.ReceivedPacketBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceivedPacket>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



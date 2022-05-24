Type: SLSEntityCommandBufferSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SLSEntityCommandBufferSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ECBSyncPointManager existingSystem = world.GetExistingSystem<ProjectM.ECBSyncPointManager>()
		this._SyncPointManager = existingSystem

		if (this._SyncPointManager == 0)
		    System.String[] local4 = new System.String[5]

		    if ("ECBSyncPointManager does not exist in world " != 0)

		        if ("ECBSyncPointManager does not exist in world " == 0)
                    goto INSN_182EDB0D7
                endif
		    endif
            
		    local4[0] = "ECBSyncPointManager does not exist in world "

		    Unity.Entities.World world2 = base.World
		    System.String Name = world2.<Name>k__BackingField

		    if (Name == 0)
                goto INSN_182EDAF55
            endif

		    if (world2 == 0)
                goto INSN_182EDB0F7
            endif

		    INSN_182EDAF55:
		    local4[1] = Name

		    if (" where system " == 0)
                goto INSN_182EDAF99
            endif

		    if (" where system " == 0)
                goto INSN_182EDB117
            endif

		    INSN_182EDAF99:
		    local4[2] = " where system "

		    System.Type type = base.GetType()

		    System.String name = type.Name

		    if (name == 0)
                goto INSN_182EDAFF9
            endif

		    if (name == 0)
                goto INSN_182EDB137
            endif

		    INSN_182EDAFF9:
		    local4[3] = name

		    if (" tried to use it." == 0)
                goto INSN_182EDB03D
            endif

		    if (" tried to use it." == 0)
                goto INSN_182EDB157
            endif

		    INSN_182EDB03D:
		    local4[4] = " tried to use it."

		    System.String string = System.String.Concat(local4) //(String[] values)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		System.Collections.Generic.List`1<ProjectM.SLSEntityCommandBufferSystem/QueuedCommandBuffer> list = new System.Collections.Generic.List`1<ProjectM.SLSEntityCommandBufferSystem/QueuedCommandBuffer>()

		list..ctor()
		this._QueuedCommandBuffers = list

		base.OnCreate()
		return
		throw new System.NullReferenceException()

		INSN_182EDB0D7:

		INSN_182EDB0F7:

		INSN_182EDB117:

		INSN_182EDB137:

		INSN_182EDB157:



	Generated Pseudocode:

	Declaring Type: ProjectM.SLSEntityCommandBufferSystem
	System.Void OnUpdate()

		this.AssertCommandBuffersCreatedWithinSyncPoints()
		System.Collections.Generic.List`1<ProjectM.SLSEntityCommandBufferSystem/QueuedCommandBuffer> _QueuedCommandBuffers = this._QueuedCommandBuffers

		_QueuedCommandBuffers.Clear()
		ulong local3 = 0
		this._FirstRestrictedECB_HardSyncPoint = local3
		this._FirstRestrictedECB_FrameSyncPoint = local3

		base.OnUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SLSEntityCommandBufferSystem
	System.Void AssertCommandBuffersCreatedWithinSyncPoints()
		ProjectM.ECBSyncPointManager _SyncPointManager = this._SyncPointManager

		System.Type type = base.GetType()

		System.String name = type.Name

		System.String string = System.String.Concat("OnCreate has not been run for ", name) //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)
		ProjectM.ECBSyncPointManager _SyncPointManager2 = this._SyncPointManager
		ProjectM.ECBSyncPointId CurrentSyncPoint = _SyncPointManager2.<CurrentSyncPoint>k__BackingField
		System.Nullable`1<System.Int32> _FirstRestrictedECB_HardSyncPoint = this._FirstRestrictedECB_HardSyncPoint
		System.Int64 local11 = 1
		ulong local12 = 0

		if ( != local12)

		    System.Int32 value = .Value

		    if (value < )

		        Unity.Entities.World world = base.World

		        Unity.Entities.ComponentSystemBase systemFromId = Unity.Entities.UnsafeWorldUtility.GetSystemFromId()

		        if (systemFromId != 0)

		            System.Type type2 = systemFromId.GetType()

		            System.String name2 = type2.Name
		        else
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.SLSEntityCommandBufferSystem/QueuedCommandBuffer> _QueuedCommandBuffers = this._QueuedCommandBuffers

		        if (local12 < )
		            ulong local22 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = _QueuedCommandBuffers._items
		            T t = _items[local12]

		            System.Boolean boolean = ProjectM.SLSEntityCommandBufferSystem.CreatedBeforeRestrictingSyncPoint()

		            Unity.Entities.World world2 = base.World

		            Unity.Entities.ComponentSystemBase systemFromId2 = Unity.Entities.UnsafeWorldUtility.GetSystemFromId()

		            if (systemFromId2 != 0)

		                System.Type type3 = systemFromId2.GetType()

		                System.String name3 = type3.Name
		            else
		            endif
                    

		            System.String string2 = System.String.Format("CommandBuffer error - A 'hard sync point' existed between execution of {0} which created an EntityCommandBuffer for {1}. The CommandBuffer was not allowed to exist with unprocessed data over these sync points. The system that triggered the sync point was '{2}'. Please fix.", "<NULL>", this, "<NULL>") //(String format, Object arg0, Object arg1, Object arg2)

		            UnityEngine.Debug.LogError(string2) //(Object message)
		            System.Collections.Generic.List`1<ProjectM.SLSEntityCommandBufferSystem/QueuedCommandBuffer> _QueuedCommandBuffers2 = this._QueuedCommandBuffers
		            local12 += 1
		            local12 += 20

		            if (_QueuedCommandBuffers2 == 0)
		            endwhile
                    
		            goto INSN_182EDA766
                    
		        else
		        endif
                
		        System.Nullable`1<System.Int32> _FirstRestrictedECB_FrameSyncPoint = this._FirstRestrictedECB_FrameSyncPoint

		        if (local11 == 0)
		        endif
                

		        if ( == local12)
                    goto INSN_182EDA932
                endif

		        System.Int32 value2 = .Value

		        if (value2 >= CurrentSyncPoint)
                    goto INSN_182EDA932
                endif

		        Unity.Entities.World world3 = base.World

		        Unity.Entities.ComponentSystemBase systemFromId3 = Unity.Entities.UnsafeWorldUtility.GetSystemFromId()

		        if (systemFromId3 == 0)
                    goto INSN_182EDA819
                endif

		        System.Type type4 = systemFromId3.GetType()

		        System.String name4 = type4.Name

		        INSN_182EDA819:
		        System.Collections.Generic.List`1<ProjectM.SLSEntityCommandBufferSystem/QueuedCommandBuffer> _QueuedCommandBuffers3 = this._QueuedCommandBuffers

		        while (local12 < )
		            ulong local47 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items2 = _QueuedCommandBuffers3._items
		            System.Int32 local50 = CurrentSyncPoint.FrameSyncPoint
		            T t2 = _items2[local12]

		            System.Boolean boolean2 = ProjectM.SLSEntityCommandBufferSystem.CreatedBeforeRestrictingSyncPoint()

		            Unity.Entities.World world4 = base.World

		            Unity.Entities.ComponentSystemBase systemFromId4 = Unity.Entities.UnsafeWorldUtility.GetSystemFromId()

		            if (systemFromId4 != 0)

		                System.Type type5 = systemFromId4.GetType()

		                System.String name5 = type5.Name
		            else
		            endif
                    

		            System.String string3 = System.String.Format("CommandBuffer error - A 'frame sync point' existed between execution of {0} which created an EntityCommandBuffer for {1}. The CommandBuffer was not allowed to exist with unprocessed data over these sync points. The system that triggered the sync point was '{2}'. Please fix.", "<NULL>", this, "<NULL>") //(String format, Object arg0, Object arg1, Object arg2)

		            UnityEngine.Debug.LogError(string3) //(Object message)
		            System.Collections.Generic.List`1<ProjectM.SLSEntityCommandBufferSystem/QueuedCommandBuffer> _QueuedCommandBuffers4 = this._QueuedCommandBuffers
		            local12 += 1
		            local12 += 20
		        endwhile
                
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SLSEntityCommandBufferSystem
	static System.Boolean CreatedBeforeRestrictingSyncPoint(System.Nullable`1<System.Int32> restrictedValue, System.Int32 currentSyncPoint)

		if ( == 0)
		    ulong local2 = 0
		    return local2
		endif
        

		System.Int32 value = .Value
		System.Boolean local4 = value < currentSyncPoint
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.SLSEntityCommandBufferSystem
	Unity.Entities.EntityCommandBuffer CreateCommandBuffer()

		il2cppMethodInfo.NewCommandBuffer(True, True) //(Boolean restrictForCurrentSyncPoint_Hard, Boolean restrictForCurrentSyncPoint_Frame)

		Unity.Entities.EntityCommandBuffer entityCommandBuffer = .CreateCommandBuffer()
		this. = constant4
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.SLSEntityCommandBufferSystem
	Unity.Entities.EntityCommandBuffer CreateCommandBufferForNextFrame()

		if ("{il2cpp array field il2cppMethodInfo->}" == 0)

		    ..ctor()
		    il2cppMethodInfo. = local1
		endif
        

		..ctor()

		Unity.Entities.World world = il2cppMethodInfo.World

		Unity.Entities.SystemTypeId executingSystemID = Unity.Entities.UnsafeWorldUtility.GetExecutingSystemID(world) //(World world)

		world.Add()

		Unity.Entities.EntityCommandBuffer entityCommandBuffer = .CreateCommandBuffer()
		this. = constant19
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SLSEntityCommandBufferSystem
	EntityCommandBufferSafe CreateCommandBufferSafe()

		il2cppMethodInfo.NewCommandBuffer(True, True) //(Boolean restrictForCurrentSyncPoint_Hard, Boolean restrictForCurrentSyncPoint_Frame)

		Unity.Entities.EntityCommandBuffer entityCommandBuffer = .CreateCommandBuffer()
		this. = constant4
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.SLSEntityCommandBufferSystem
	EntityCommandBufferSafe CreateCommandBufferSafeForNextFrame()

		if ("{il2cpp array field il2cppMethodInfo->}" == 0)

		    ..ctor()
		    il2cppMethodInfo. = local1
		endif
        

		..ctor()

		Unity.Entities.World world = il2cppMethodInfo.World

		Unity.Entities.SystemTypeId executingSystemID = Unity.Entities.UnsafeWorldUtility.GetExecutingSystemID(world) //(World world)

		world.Add()

		Unity.Entities.EntityCommandBuffer entityCommandBuffer = .CreateCommandBuffer()
		this. = constant19
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SLSEntityCommandBufferSystem
	System.Void NewCommandBuffer(System.Boolean restrictForCurrentSyncPoint_Hard, System.Boolean restrictForCurrentSyncPoint_Frame)
		ProjectM.ECBSyncPointManager _SyncPointManager = this._SyncPointManager
		ProjectM.ECBSyncPointId CurrentSyncPoint = _SyncPointManager.<CurrentSyncPoint>k__BackingField
		ulong local5 = 0

		if (restrictForCurrentSyncPoint_Hard != False)

		    if ( == local5)

		        ..ctor(restrictForCurrentSyncPoint_Hard) //(T value)
		        this._FirstRestrictedECB_HardSyncPoint = local5
		    endif
            

		    if (restrictForCurrentSyncPoint_Frame == False)
                goto INSN_182EDAD4B
            endif

		    if ( != local5)
                goto INSN_182EDAD4B
            endif

		    ..ctor(CurrentSyncPoint) //(T value)
		    this._FirstRestrictedECB_FrameSyncPoint = local5

		    INSN_182EDAD4B:

		    if (restrictForCurrentSyncPoint_Hard == False)
                goto INSN_182EDAD71
            endif

		    ..ctor()

		    INSN_182EDAD71:

		    if (restrictForCurrentSyncPoint_Frame == False)
                goto INSN_182EDAD9D
            endif

		    ..ctor(CurrentSyncPoint) //(T value)

		    INSN_182EDAD9D:

		    Unity.Entities.World world = base.World

		    Unity.Entities.SystemTypeId executingSystemID = Unity.Entities.UnsafeWorldUtility.GetExecutingSystemID(world) //(World world)
		    System.Collections.Generic.List`1<ProjectM.SLSEntityCommandBufferSystem/QueuedCommandBuffer> _QueuedCommandBuffers = this._QueuedCommandBuffers

		    _QueuedCommandBuffers.Add(local5) //(T item)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SLSEntityCommandBufferSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SLSEntityCommandBufferSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



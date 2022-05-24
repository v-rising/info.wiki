Type: SetupWeakRefsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acbbbkhfijc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acbbbkhfijc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acbbbkhfijc snapshot_acbbbkhfijc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acbbbkhfijc>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 8

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 2

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CBC47
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801CBC47:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801CBD17
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801CBD17:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801CBDED
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801CBDED:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acbbdiefgbd(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acbbdiefgbd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acbbdiefgbd snapshot_acbbdiefgbd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acbbdiefgbd>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 11

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 9

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CC095
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801CC095:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acbbgiidegf(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acbbgiidegf was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acbbgiidegf snapshot_acbbgiidegf = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acbbgiidegf>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acbfcjichfb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acbfcjichfb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acbfcjichfb snapshot_acbfcjichfb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acbfcjichfb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acbgdcddbgg(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acbgdcddbgg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acbgdcddbgg snapshot_acbgdcddbgg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acbgdcddbgg>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 16

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 17

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 19

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 20

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 21

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 18

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CC6D4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801CC6D4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acbicfeedbb(Unity.Entities.Entity snapshotEntity)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean != False)
            goto INSN_1801CC7CB
        endif

		UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acbicfeedbb was missing it's SnapshotComponent.") //(Object message)
		return

		INSN_1801CC7CB:

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acbicfeedbb snapshot_acbicfeedbb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acbicfeedbb>()
		System.Int64 local9 = 22

		[instruction error - managed method being called is null]
		 += 120
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 23

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 24

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 25

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acbiddcjjid(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acbiddcjjid was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acbiddcjjid snapshot_acbiddcjjid = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acbiddcjjid>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_accbhjcjfki(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_accbhjcjfki was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_accbhjcjfki snapshot_accbhjcjfki = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_accbhjcjfki>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 29

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 30

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 32

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 33

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 34

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 31

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CCDA4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801CCDA4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acchhgcjcbh(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acchhgcjcbh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acchhgcjcbh snapshot_acchhgcjcbh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acchhgcjcbh>()
		System.Int64 local9 = 35

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local13 = 36

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local17 = 37

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acchibekekj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acchibekekj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acchibekekj snapshot_acchibekekj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acchibekekj>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acchjieeeic(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acchjieeeic was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acchjieeeic snapshot_acchjieeeic = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acchjieeeic>()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length
		ulong local14 = 0

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CD315
        endif

		ProjectM.Network.Snapshot_TeamAllies item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local14 += 1

		System.Int32 length3 = .Length

		INSN_1801CD315:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_accjchjdbjk(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_accjchjdbjk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_accjchjdbjk snapshot_accjchjdbjk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_accjchjdbjk>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 43

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 44

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 47

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 41

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CD687
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801CD687:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801CD757
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801CD757:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801CD833
        endif

		T item8 = .Item
		  = .

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801CD833:

		Unity.Entities.DynamicBuffer`1<T> item9 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length10 = .Length

		.SetBufferLength()

		System.Int32 length11 = .Length

		if (length11 <= 0)
            goto INSN_1801CD8F5
        endif

		ProjectM.Network.Snapshot_SpawnedUnitsBuffer item10 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length12 = .Length

		INSN_1801CD8F5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acdhdgfddec(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acdhdgfddec was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acdhdgfddec snapshot_acdhdgfddec = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acdhdgfddec>()
		System.Int64 local9 = 48

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 49

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 50

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 51

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acdibjhbgdc(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acdibjhbgdc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acdibjhbgdc snapshot_acdibjhbgdc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acdibjhbgdc>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 52

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CDD45
        endif

		ProjectM.Network.Snapshot_TeamAllies item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801CDD45:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acdjdjkckhd(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acdjdjkckhd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acdjdjkckhd snapshot_acdjdjkckhd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acdjdjkckhd>()
		System.Int64 local9 = 54

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local13 = 55

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local17 = 56

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acdjighgcci(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acdjighgcci was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acdjighgcci snapshot_acdjighgcci = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acdjighgcci>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acdkkhcbdcg(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acdkkhcbdcg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acdkkhcbdcg snapshot_acdkkhcbdcg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acdkkhcbdcg>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 60

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 58

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CE312
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801CE312:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acecggedbff(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acecggedbff was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acecggedbff snapshot_acecggedbff = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acecggedbff>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aceehcgeedj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aceehcgeedj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aceehcgeedj snapshot_aceehcgeedj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aceehcgeedj>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acegbdcgkdf(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acegbdcgkdf was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acegbdcgkdf snapshot_acegbdcgkdf = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acegbdcgkdf>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aceihfcgifd(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aceihfcgifd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aceihfcgifd snapshot_aceihfcgifd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aceihfcgifd>()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length
		ulong local14 = 0

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CEA13
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local14 += 1

		System.Int32 length3 = .Length

		INSN_1801CEA13:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acekdgegehc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acekdgegehc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acekdgegehc snapshot_acekdgegehc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acekdgegehc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acekjgheehk(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acekjgheehk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acekjgheehk snapshot_acekjgheehk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acekjgheehk>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acfdjbbjgcc(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acfdjbbjgcc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acfdjbbjgcc snapshot_acfdjbbjgcc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acfdjbbjgcc>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 71

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CEF72
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801CEF72:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acffdcbcbhg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acffdcbcbhg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acffdcbcbhg snapshot_acffdcbcbhg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acffdcbcbhg>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acffkjdigeg(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acffkjdigeg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acffkjdigeg snapshot_acffkjdigeg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acffkjdigeg>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 76

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 77

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 74

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CF3B2
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801CF3B2:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acfhdekidie(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acfhdekidie was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acfhdekidie snapshot_acfhdekidie = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acfhdekidie>()
		System.Int64 local9 = 78

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 79

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 80

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 81

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acfifekkjc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acfifekkjc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acfifekkjc snapshot_acfifekkjc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acfifekkjc>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 85

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 86

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 88

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 83

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CF8E8
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801CF8E8:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801CF9B7
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801CF9B7:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801CFA8D
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801CFA8D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acfikjcfik(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acfikjcfik was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acfikjcfik snapshot_acfikjcfik = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acfikjcfik>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acfkffibjcb(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acfkffibjcb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acfkffibjcb snapshot_acfkffibjcb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acfkffibjcb>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 92

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 93

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 94

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 91

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801CFEE5
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801CFEE5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acfkidjgddc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acfkidjgddc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acfkidjgddc snapshot_acfkidjgddc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acfkidjgddc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acgbiiekebj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acgbiiekebj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acgbiiekebj snapshot_acgbiiekebj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acgbiiekebj>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acgchdfhdbe(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acgchdfhdbe was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acgchdfhdbe snapshot_acgchdfhdbe = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acgchdfhdbe>()
		System.Int64 local9 = 97

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local14 = 98

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local18 = 99

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acgdheedfjf(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acgdheedfjf was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acgdheedfjf snapshot_acgdheedfjf = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acgdheedfjf>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acgfefhihji(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acgfefhihji was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acgfefhihji snapshot_acgfefhihji = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acgfefhihji>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acggfcbekbj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acggfcbekbj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acggfcbekbj snapshot_acggfcbekbj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acggfcbekbj>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acggiegdeeh(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acggiegdeeh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acggiegdeeh snapshot_acggiegdeeh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acggiegdeeh>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 106

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 107

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 108

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 105

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D0AA5
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D0AA5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acgiefhffcg(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acgiefhffcg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acgiefhffcg snapshot_acgiefhffcg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acgiefhffcg>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 112

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 113

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 114

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 110

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D0DC6
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D0DC6:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801D0E96
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801D0E96:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acgiifkebgg(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acgiifkebgg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acgiifkebgg snapshot_acgiifkebgg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acgiifkebgg>()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length
		ulong local14 = 0

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D10E5
        endif

		ProjectM.Network.Snapshot_TeamAllies item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local14 += 1

		System.Int32 length3 = .Length

		INSN_1801D10E5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_achcbdhidik(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_achcbdhidik was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_achcbdhidik snapshot_achcbdhidik = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_achcbdhidik>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_achdjgjdgkk(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_achdjgjdgkk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_achdjgjdgkk snapshot_achdjgjdgkk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_achdjgjdgkk>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_achfcefeheb(Unity.Entities.Entity snapshotEntity)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean != False)
            goto INSN_1801D148B
        endif

		UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_achfcefeheb was missing it's SnapshotComponent.") //(Object message)
		return

		INSN_1801D148B:

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_achfcefeheb snapshot_achfcefeheb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_achfcefeheb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_achhgjihdbi(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_achhgjihdbi was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_achhgjihdbi snapshot_achhgjihdbi = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_achhgjihdbi>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_achiciebgd(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_achiciebgd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_achiciebgd snapshot_achiciebgd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_achiciebgd>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_achjkdcbged(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_achjkdcbged was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_achjkdcbged snapshot_achjkdcbged = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_achjkdcbged>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 123

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 124

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 126

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int32 0 = 127

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		System.Int32 0 = 125

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D1B95
        endif

		T item4 = .Item
		  = .

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D1B95:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801D1C6D
        endif

		T item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801D1C6D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_achjkedegdi(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_achjkedegdi was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_achjkedegdi snapshot_achjkedegdi = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_achjkedegdi>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acicgdceicd(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acicgdceicd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acicgdceicd snapshot_acicgdceicd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acicgdceicd>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D20C7
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D20C7:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801D2197
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801D2197:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801D226D
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801D226D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acifkidfebh(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acifkidfebh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acifkidfebh snapshot_acifkidfebh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acifkidfebh>()
		System.Int64 local9 = 137

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local14 = 138

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local18 = 139

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acigkbdedfb(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acigkbdedfb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acigkbdedfb snapshot_acigkbdedfb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acigkbdedfb>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D26A5
        endif

		ProjectM.Network.Snapshot_AbilityStateBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801D26A5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acihcehbbb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acihcehbbb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acihcehbbb snapshot_acihcehbbb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acihcehbbb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acihijhigic(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acihijhigic was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acihijhigic snapshot_acihijhigic = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acihijhigic>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D2C05
        endif

		T item4 = .Item
		  = .

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801D2C05:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801D2CDD
        endif

		T item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length6 = .Length

		INSN_1801D2CDD:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801D2DA7
        endif

		ProjectM.Network.Snapshot_UnlockedWaypointElement item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length9 = .Length

		INSN_1801D2DA7:

		Unity.Entities.DynamicBuffer`1<T> item9 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length10 = .Length

		.SetBufferLength()

		System.Int32 length11 = .Length

		if (length11 <= 0)
            goto INSN_1801D2E7D
        endif

		T item10 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length12 = .Length

		INSN_1801D2E7D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aciibfcbfdb(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aciibfcbfdb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aciibfcbfdb snapshot_aciibfcbfdb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aciibfcbfdb>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D31E4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D31E4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acikghjjgki(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acikghjjgki was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acikghjjgki snapshot_acikghjjgki = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acikghjjgki>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acjjbjckbif(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acjjbjckbif was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acjjbjckbif snapshot_acjjbjckbif = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acjjbjckbif>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D36A4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D36A4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_acjjfhbcfib(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_acjjfhbcfib was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_acjjfhbcfib snapshot_acjjfhbcfib = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_acjjfhbcfib>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D3995
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D3995:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ackbhgekeci(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ackbhgekeci was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ackbhgekeci snapshot_ackbhgekeci = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ackbhgekeci>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ackchfegcjc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ackchfegcjc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ackchfegcjc snapshot_ackchfegcjc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ackchfegcjc>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ackebkbdbjj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ackebkbdbjj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ackebkbdbjj snapshot_ackebkbdbjj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ackebkbdbjj>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ackedfddchd(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ackedfddchd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ackedfddchd snapshot_ackedfddchd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ackedfddchd>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D4056
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D4056:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801D4126
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801D4126:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ackffdikde(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ackffdikde was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ackffdikde snapshot_ackffdikde = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ackffdikde>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ackjbcfijee(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ackjbcfijee was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ackjbcfijee snapshot_ackjbcfijee = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ackjbcfijee>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ackkecjdkk(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ackkecjdkk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ackkecjdkk snapshot_ackkecjdkk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ackkecjdkk>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adbbickeikd(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adbbickeikd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adbbickeikd snapshot_adbbickeikd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adbbickeikd>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adbbihgbbcd(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adbbihgbbcd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adbbihgbbcd snapshot_adbbihgbbcd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adbbihgbbcd>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D4A24
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D4A24:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adbcfbdeged(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adbcfbdeged was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adbcfbdeged snapshot_adbcfbdeged = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adbcfbdeged>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D4D84
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D4D84:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adbfkjhfcjd(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adbfkjhfcjd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adbfkjhfcjd snapshot_adbfkjhfcjd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adbfkjhfcjd>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adbgiccjej(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adbgiccjej was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adbgiccjej snapshot_adbgiccjej = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adbgiccjej>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adbhchjbgek(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adbhchjbgek was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adbhchjbgek snapshot_adbhchjbgek = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adbhchjbgek>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adbijghdjjj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adbijghdjjj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adbijghdjjj snapshot_adbijghdjjj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adbijghdjjj>()
		System.Int64 local9 = 201

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local13 = 202

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local17 = 203

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adbjcebiefe(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adbjcebiefe was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adbjcebiefe snapshot_adbjcebiefe = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adbjcebiefe>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adbkeikkjje(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adbkeikkjje was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adbkeikkjje snapshot_adbkeikkjje = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adbkeikkjje>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D56B5
        endif

		ProjectM.Network.Snapshot_AbilityStateBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D56B5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adccijgghib(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adccijgghib was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adccijgghib snapshot_adccijgghib = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adccijgghib>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adceikdejbj(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adceikdejbj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adceikdejbj snapshot_adceikdejbj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adceikdejbj>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D5B55
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D5B55:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801D5C25
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801D5C25:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adcffihkckj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adcffihkckj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adcffihkckj snapshot_adcffihkckj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adcffihkckj>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D5F87
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D5F87:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801D6057
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801D6057:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801D612D
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801D612D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adekhbkfjb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adekhbkfjb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adekhbkfjb snapshot_adekhbkfjb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adekhbkfjb>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adgbkkgkkc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adgbkkgkkc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adgbkkgkkc snapshot_adgbkkgkkc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adgbkkgkkc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adgeikeeie(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adgeikeeie was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adgeikeeie snapshot_adgeikeeie = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adgeikeeie>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D6714
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D6714:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adibhfhhkg(Unity.Entities.Entity snapshotEntity)

		if (constant1 == 0)
		endif
        
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean != False)
            goto INSN_1801D682F
        endif

		UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adibhfhhkg was missing it's SnapshotComponent.") //(Object message)
		return

		INSN_1801D682F:

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adibhfhhkg snapshot_adibhfhhkg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adibhfhhkg>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D6A05
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D6A05:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adicijbhif(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adicijbhif was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adicijbhif snapshot_adicijbhif = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adicijbhif>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D6D26
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D6D26:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801D6DF6
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801D6DF6:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_adkecehjdk(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_adkecehjdk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_adkecehjdk snapshot_adkecehjdk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_adkecehjdk>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aebfefikfc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aebfefikfc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aebfefikfc snapshot_aebfefikfc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aebfefikfc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aefjjgjbke(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aefjjgjbke was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aefjjgjbke snapshot_aefjjgjbke = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aefjjgjbke>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aegjbedggh(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aegjbedggh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aegjbedggh snapshot_aegjbedggh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aegjbedggh>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aehjcdjkif(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aehjcdjkif was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aehjcdjkif snapshot_aehjcdjkif = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aehjcdjkif>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_afbccdjefd(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_afbccdjefd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_afbccdjefd snapshot_afbccdjefd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_afbccdjefd>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D7835
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801D7835:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801D7905
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length6 = .Length

		INSN_1801D7905:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_afdgigchdc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_afdgigchdc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_afdgigchdc snapshot_afdgigchdc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_afdgigchdc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_afghjhgcgk(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_afghjhgcgk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_afghjhgcgk snapshot_afghjhgcgk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_afghjhgcgk>()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length
		ulong local14 = 0

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D7CB3
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local14 += 1

		System.Int32 length3 = .Length

		INSN_1801D7CB3:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_afjikicbgg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_afjikicbgg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_afjikicbgg snapshot_afjikicbgg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_afjikicbgg>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D8057
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D8057:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801D8127
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801D8127:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801D81FD
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801D81FD:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_afkfkjibhc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_afkfkjibhc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_afkfkjibhc snapshot_afkfkjibhc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_afkfkjibhc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_agcdcgkeec(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_agcdcgkeec was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_agcdcgkeec snapshot_agcdcgkeec = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_agcdcgkeec>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D86B8
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D86B8:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801D8787
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801D8787:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801D885D
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801D885D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ageibdbfgh(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ageibdbfgh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ageibdbfgh snapshot_ageibdbfgh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ageibdbfgh>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_agfgchgici(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_agfgchgici was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_agfgchgici snapshot_agfgchgici = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_agfgchgici>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aghhkgkfc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aghhkgkfc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aghhkgkfc snapshot_aghhkgkfc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aghhkgkfc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aghifcfffi(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aghifcfffi was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aghifcfffi snapshot_aghifcfffi = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aghifcfffi>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		[instruction error - managed method being called is null]

		System.Int32 length2 = .Length
		length = length2

		.SetBufferLength()

		[instruction error - managed method being called is null]
		length = length2

		System.Int32 length3 = .Length
		length = length3

		.SetBufferLength()

		System.Int32 length4 = .Length

		if (length4 <= 0)
            goto INSN_1801D9082
        endif

		T item4 = .Item
		  = .
		  = .

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length5 = .Length

		INSN_1801D9082:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length6 = .Length

		.SetBufferLength()

		System.Int32 length7 = .Length

		if (length7 <= 0)
            goto INSN_1801D9159
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length8 = .Length

		INSN_1801D9159:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length9 = .Length

		.SetBufferLength()

		System.Int32 length10 = .Length

		if (length10 <= 0)
            goto INSN_1801D9235
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length11 = .Length

		INSN_1801D9235:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_agijkdicg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_agijkdicg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_agijkdicg snapshot_agijkdicg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_agijkdicg>()
		System.Int64 local9 = 283

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int64 local14 = 284

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local17 = 285

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local20 = 286

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_agjkgikkig(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_agjkgikkig was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_agjkgikkig snapshot_agjkgikkig = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_agjkgikkig>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D96B5
        endif

		ProjectM.Network.Snapshot_AbilityStateBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801D96B5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_agkckkkggd(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_agkckkkggd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_agkckkkggd snapshot_agkckkkggd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_agkckkkggd>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D9945
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801D9945:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ahdjiiciii(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ahdjiiciii was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ahdjiiciii snapshot_ahdjiiciii = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ahdjiiciii>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801D9C94
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801D9C94:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ahfefkecik(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ahfefkecik was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ahfefkecik snapshot_ahfefkecik = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ahfefkecik>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DA047
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801DA047:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801DA117
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length6 = .Length

		INSN_1801DA117:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801DA1ED
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length9 = .Length

		INSN_1801DA1ED:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ahigebidif(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ahigebidif was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ahigebidif snapshot_ahigebidif = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ahigebidif>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ahkijdhjcb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ahkijdhjcb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ahkijdhjcb snapshot_ahkijdhjcb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ahkijdhjcb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aibekkdcci(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aibekkdcci was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aibekkdcci snapshot_aibekkdcci = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aibekkdcci>()
		System.Int64 local9 = 311

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int64 local14 = 312

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local17 = 313

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local20 = 314

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aicgdjfcgb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aicgdjfcgb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aicgdjfcgb snapshot_aicgdjfcgb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aicgdjfcgb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aiebecdijh(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aiebecdijh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aiebecdijh snapshot_aiebecdijh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aiebecdijh>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aiegffgeig(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aiegffgeig was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aiegffgeig snapshot_aiegffgeig = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aiegffgeig>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DAC55
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DAC55:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801DAD25
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801DAD25:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aieikfcbfb(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aieikfcbfb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aieikfcbfb snapshot_aieikfcbfb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aieikfcbfb>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DB084
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DB084:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aigckchgfh(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aigckchgfh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aigckchgfh snapshot_aigckchgfh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aigckchgfh>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_aijfkbhbe(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_aijfkbhbe was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_aijfkbhbe snapshot_aijfkbhbe = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_aijfkbhbe>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DB5A4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DB5A4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ajbcdehdej(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ajbcdehdej was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ajbcdehdej snapshot_ajbcdehdej = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ajbcdehdej>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DBA65
        endif

		T item4 = .Item
		  = .

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DBA65:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801DBB3D
        endif

		T item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801DBB3D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ajbkbbebbh(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ajbkbbebbh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ajbkbbebbh snapshot_ajbkbbebbh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ajbkbbebbh>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DBEA4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DBEA4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ajcejdgdjc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ajcejdgdjc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ajcejdgdjc snapshot_ajcejdgdjc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ajcejdgdjc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ajchjhccfg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ajchjhccfg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ajchjhccfg snapshot_ajchjhccfg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ajchjhccfg>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ajefcdjgkj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ajefcdjgkj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ajefcdjgkj snapshot_ajefcdjgkj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ajefcdjgkj>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ajghhigdb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ajghhigdb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ajghhigdb snapshot_ajghhigdb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ajghhigdb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ajgkhchijb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ajgkhchijb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ajgkhchijb snapshot_ajgkhchijb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ajgkhchijb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ajkjfhhcgb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ajkjfhhcgb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ajkjfhhcgb snapshot_ajkjfhhcgb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ajkjfhhcgb>()
		System.Int64 local9 = 366

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local14 = 367

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local18 = 368

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_akdddhikjj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_akdddhikjj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_akdddhikjj snapshot_akdddhikjj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_akdddhikjj>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_akdhbfiiid(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_akdhbfiiid was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_akdhbfiiid snapshot_akdhbfiiid = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_akdhbfiiid>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_akeecccfhj(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_akeecccfhj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_akeecccfhj snapshot_akeecccfhj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_akeecccfhj>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DCD26
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DCD26:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801DCDF6
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801DCDF6:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_akfbbffjcg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_akfbbffjcg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_akfbbffjcg snapshot_akfbbffjcg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_akfbbffjcg>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_akfbhccbb(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_akfbhccbb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_akfbhccbb snapshot_akfbhccbb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_akfbhccbb>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DD276
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DD276:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801DD346
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801DD346:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_akfjgghjgf(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_akfjgghjgf was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_akfjgghjgf snapshot_akfjgghjgf = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_akfjgghjgf>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DD6A4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DD6A4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_akhiekbd(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_akhiekbd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_akhiekbd snapshot_akhiekbd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_akhiekbd>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cbffeddche(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cbffeddche was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cbffeddche snapshot_cbffeddche = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cbffeddche>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cbgbkckhck(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cbgbkckhck was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cbgbkckhck snapshot_cbgbkckhck = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cbgbkckhck>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DDCA7
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DDCA7:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801DDD77
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801DDD77:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801DDE53
        endif

		T item8 = .Item
		  = .

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801DDE53:

		Unity.Entities.DynamicBuffer`1<T> item9 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length10 = .Length

		.SetBufferLength()

		System.Int32 length11 = .Length

		if (length11 <= 0)
            goto INSN_1801DDF15
        endif

		ProjectM.Network.Snapshot_SpawnedUnitsBuffer item10 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length12 = .Length

		INSN_1801DDF15:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cbggkebbfk(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cbggkebbfk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cbggkebbfk snapshot_cbggkebbfk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cbggkebbfk>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cbhgjekbkj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cbhgjekbkj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cbhgjekbkj snapshot_cbhgjekbkj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cbhgjekbkj>()
		System.Int64 local9 = 402

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local14 = 403

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local18 = 404

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cbigbbcgb(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cbigbbcgb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cbigbbcgb snapshot_cbigbbcgb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cbigbbcgb>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DE522
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DE522:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cbkfhfcjb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cbkfhfcjb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cbkfhfcjb snapshot_cbkfhfcjb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cbkfhfcjb>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ccbfibgeci(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ccbfibgeci was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ccbfibgeci snapshot_ccbfibgeci = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ccbfibgeci>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ccbgkdfjhj(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ccbgkdfjhj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ccbgkdfjhj snapshot_ccbgkdfjhj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ccbgkdfjhj>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DEB04
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DEB04:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cccffebffc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cccffebffc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cccffebffc snapshot_cccffebffc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cccffebffc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cccggcfdkg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cccggcfdkg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cccggcfdkg snapshot_cccggcfdkg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cccggcfdkg>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ccejifhghg(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ccejifhghg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ccejifhghg snapshot_ccejifhghg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ccejifhghg>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DF0D6
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DF0D6:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801DF1A6
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801DF1A6:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ccgjgbjcgi(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ccgjgbjcgi was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ccgjgbjcgi snapshot_ccgjgbjcgi = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ccgjgbjcgi>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cdciecbgkc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cdciecbgkc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cdciecbgkc snapshot_cdciecbgkc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cdciecbgkc>()
		System.Int64 local9 = 426

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int64 local13 = 427

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local16 = 428

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local19 = 429

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cdhedjebbe(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cdhedjebbe was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cdhedjebbe snapshot_cdhedjebbe = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cdhedjebbe>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DF865
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DF865:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801DF935
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801DF935:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cdidfjjidb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cdidfjjidb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cdidfjjidb snapshot_cdidfjjidb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cdidfjjidb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cdifbbjkjh(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cdifbbjkjh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cdifbbjkjh snapshot_cdifbbjkjh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cdifbbjkjh>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801DFDB5
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801DFDB5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cdkiedkibh(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cdkiedkibh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cdkiedkibh snapshot_cdkiedkibh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cdkiedkibh>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E0114
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E0114:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cechbcjbje(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cechbcjbje was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cechbcjbje snapshot_cechbcjbje = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cechbcjbje>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cechggbfcg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cechggbfcg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cechggbfcg snapshot_cechggbfcg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cechggbfcg>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ceecjebgfd(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ceecjebgfd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ceecjebgfd snapshot_ceecjebgfd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ceecjebgfd>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cejhdeejck(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cejhdeejck was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cejhdeejck snapshot_cejhdeejck = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cejhdeejck>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cfbehkkhkj(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cfbehkkhkj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cfbehkkhkj snapshot_cfbehkkhkj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cfbehkkhkj>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E08E5
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E08E5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cfcfjiceg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cfcfjiceg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cfcfjiceg snapshot_cfcfjiceg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cfcfjiceg>()
		System.Int64 local9 = 457

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local14 = 458

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local18 = 459

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cfedcgehh(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cfedcgehh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cfedcgehh snapshot_cfedcgehh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cfedcgehh>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cfgkbcdgkk(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cfgkbcdgkk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cfgkbcdgkk snapshot_cfgkbcdgkk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cfgkbcdgkk>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cfhbdjggdi(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cfhbdjggdi was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cfhbdjggdi snapshot_cfhbdjggdi = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cfhbdjggdi>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E1055
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E1055:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cfiggjfcfh(Unity.Entities.Entity snapshotEntity)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean != False)
            goto INSN_1801E114B
        endif

		UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cfiggjfcfh was missing it's SnapshotComponent.") //(Object message)
		return

		INSN_1801E114B:

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cfiggjfcfh snapshot_cfiggjfcfh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cfiggjfcfh>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cfjkiefeik(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cfjkiefeik was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cfjkiefeik snapshot_cfjkiefeik = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cfjkiefeik>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E1544
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E1544:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cfkdeghg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cfkdeghg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cfkdeghg snapshot_cfkdeghg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cfkdeghg>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cgbbhfbgbj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cgbbhfbgbj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cgbbhfbgbj snapshot_cgbbhfbgbj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cgbbhfbgbj>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cgbeibighh(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cgbeibighh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cgbeibighh snapshot_cgbeibighh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cgbeibighh>()
		System.Int64 local9 = 478

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local13 = 479

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local17 = 480

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cgfegcbcgd(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cgfegcbcgd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cgfegcbcgd snapshot_cgfegcbcgd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cgfegcbcgd>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E1D24
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E1D24:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cghhdebggi(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cghhdebggi was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cghhdebggi snapshot_cghhdebggi = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cghhdebggi>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_chbdcdeiic(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_chbdcdeiic was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_chbdcdeiic snapshot_chbdcdeiic = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_chbdcdeiic>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E2185
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801E2185:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801E2255
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length6 = .Length

		INSN_1801E2255:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_chdckkkgkg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_chdckkkgkg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_chdckkkgkg snapshot_chdckkkgkg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_chdckkkgkg>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_chgdchcfjc(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_chgdchcfjc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_chgdchcfjc snapshot_chgdchcfjc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_chgdchcfjc>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E2665
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E2665:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_chiffhjbee(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_chiffhjbee was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_chiffhjbee snapshot_chiffhjbee = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_chiffhjbee>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cifcegckhg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cifcegckhg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cifcegckhg snapshot_cifcegckhg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cifcegckhg>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ciiecghfjk(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ciiecghfjk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ciiecghfjk snapshot_ciiecghfjk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ciiecghfjk>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E2C77
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E2C77:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801E2D47
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801E2D47:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801E2E1D
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801E2E1D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cjbcjhhgke(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cjbcjhhgke was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cjbcjhhgke snapshot_cjbcjhhgke = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cjbcjhhgke>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cjbjeehdbk(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cjbjeehdbk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cjbjeehdbk snapshot_cjbjeehdbk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cjbjeehdbk>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E31B5
        endif

		ProjectM.Network.Snapshot_AbilityStateBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E31B5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cjdgbjhdic(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cjdgbjhdic was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cjdgbjhdic snapshot_cjdgbjhdic = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cjdgbjhdic>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cjdgkfhfeb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cjdgkfhfeb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cjdgkfhfeb snapshot_cjdgkfhfeb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cjdgkfhfeb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cjfdcbgfgj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cjfdcbgfgj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cjfdcbgfgj snapshot_cjfdcbgfgj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cjfdcbgfgj>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cjfgbibcig(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cjfgbibcig was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cjfgbibcig snapshot_cjfgbibcig = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cjfgbibcig>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E3924
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E3924:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cjfgijjddg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cjfgijjddg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cjfgijjddg snapshot_cjfgijjddg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cjfgijjddg>()
		System.Int64 local9 = 520

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local13 = 521

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local17 = 522

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cjgbfhfgef(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cjgbfhfgef was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cjgbfhfgef snapshot_cjgbfhfgef = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cjgbfhfgef>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cjgjikgcie(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cjgjikgcie was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cjgjikgcie snapshot_cjgjikgcie = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cjgjikgcie>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cjhfgieeig(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cjhfgieeig was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cjhfgieeig snapshot_cjhfgieeig = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cjhfgieeig>()
		System.Int64 local9 = 526

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local14 = 527

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local18 = 528

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cjihkhbkkc(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cjihkhbkkc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cjihkhbkkc snapshot_cjihkhbkkc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cjihkhbkkc>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E42A4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E42A4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_cjjjckihek(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_cjjjckihek was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_cjjjckihek snapshot_cjjjckihek = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_cjjjckihek>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ckdhkjjkji(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ckdhkjjkji was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ckdhkjjkji snapshot_ckdhkjjkji = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ckdhkjjkji>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E47B7
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E47B7:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801E4887
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801E4887:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801E495D
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801E495D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ckheegjcde(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ckheegjcde was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ckheegjcde snapshot_ckheegjcde = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ckheegjcde>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E4C95
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801E4C95:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801E4D65
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length6 = .Length

		INSN_1801E4D65:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ckjgccefff(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ckjgccefff was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ckjgccefff snapshot_ckjgccefff = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ckjgccefff>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ckkddehif(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ckkddehif was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ckkddehif snapshot_ckkddehif = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ckkddehif>()
		System.Int64 local9 = 551

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local13 = 552

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local17 = 553

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_dbedicfecc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_dbedicfecc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_dbedicfecc snapshot_dbedicfecc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_dbedicfecc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_dbfehhjdb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_dbfehhjdb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_dbfehhjdb snapshot_dbfehhjdb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_dbfehhjdb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_dbgdcfkhc(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_dbgdcfkhc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_dbgdcfkhc snapshot_dbgdcfkhc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_dbgdcfkhc>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E5665
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E5665:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_dbjjcgeeki(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_dbjjcgeeki was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_dbjjcgeeki snapshot_dbjjcgeeki = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_dbjjcgeeki>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_dcbchkibhk(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_dcbchkibhk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_dcbchkibhk snapshot_dcbchkibhk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_dcbchkibhk>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_dcdjbbkec(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_dcdjbbkec was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_dcdjbbkec snapshot_dcdjbbkec = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_dcdjbbkec>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_dcebfkhcgc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_dcebfkhcgc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_dcebfkhcgc snapshot_dcebfkhcgc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_dcebfkhcgc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_dcecciefge(Unity.Entities.Entity snapshotEntity)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean != False)
            goto INSN_1801E5D0B
        endif

		UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_dcecciefge was missing it's SnapshotComponent.") //(Object message)
		return

		INSN_1801E5D0B:

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_dcecciefge snapshot_dcecciefge = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_dcecciefge>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_dcfehdgdkj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_dcfehdgdkj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_dcfehdgdkj snapshot_dcfehdgdkj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_dcfehdgdkj>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_dcfggigcfi(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_dcfggigcfi was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_dcfggigcfi snapshot_dcfggigcfi = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_dcfggigcfi>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E61B6
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E61B6:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801E6286
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801E6286:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ddgcjciic(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ddgcjciic was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ddgcjciic snapshot_ddgcjciic = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ddgcjciic>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E65E4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E65E4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_dfcjdjkjk(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_dfcjdjkjk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_dfcjdjkjk snapshot_dfcjdjkjk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_dfcjdjkjk>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_djigibich(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_djigibich was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_djigibich snapshot_djigibich = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_djigibich>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_edfkjgfch(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_edfkjgfch was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_edfkjgfch snapshot_edfkjgfch = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_edfkjgfch>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_egchihjdg(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_egchihjdg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_egchihjdg snapshot_egchihjdg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_egchihjdg>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E6D95
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E6D95:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801E6E65
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801E6E65:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_egdbjcibf(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_egdbjcibf was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_egdbjcibf snapshot_egdbjcibf = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_egdbjcibf>()
		System.Int64 local9 = 592

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int64 local13 = 593

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local16 = 594

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local19 = 595

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ehkcekjii(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ehkcekjii was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ehkcekjii snapshot_ehkcekjii = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ehkcekjii>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_eiehjkdd(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_eiehjkdd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_eiehjkdd snapshot_eiehjkdd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_eiehjkdd>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fccebbghc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fccebbghc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fccebbghc snapshot_fccebbghc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fccebbghc>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E7708
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E7708:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801E77D7
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801E77D7:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801E78AD
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801E78AD:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fdjggbfcb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fdjggbfcb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fdjggbfcb snapshot_fdjggbfcb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fdjggbfcb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fdkkidgb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fdkkidgb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fdkkidgb snapshot_fdkkidgb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fdkkidgb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fekcijijf(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fekcijijf was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fekcijijf snapshot_fekcijijf = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fekcijijf>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E7DE5
        endif

		ProjectM.Network.Snapshot_AbilityStateBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E7DE5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fekfghdhf(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fekfghdhf was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fekfghdhf snapshot_fekfghdhf = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fekfghdhf>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E80C5
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E80C5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fgcbdbbid(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fgcbdbbid was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fgcbdbbid snapshot_fgcbdbbid = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fgcbdbbid>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fgfeedggj(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fgfeedggj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fgfeedggj snapshot_fgfeedggj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fgfeedggj>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E8555
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801E8555:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801E8625
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length6 = .Length

		INSN_1801E8625:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fghjdfkid(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fghjdfkid was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fghjdfkid snapshot_fghjdfkid = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fghjdfkid>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fhcdfebdc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fhcdfebdc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fhcdfebdc snapshot_fhcdfebdc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fhcdfebdc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fhjcegehg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fhjcegehg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fhjcegehg snapshot_fhjcegehg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fhjcegehg>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E8C68
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E8C68:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801E8D37
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801E8D37:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801E8E0D
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801E8E0D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fhjkfjice(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fhjkfjice was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fhjkfjice snapshot_fhjkfjice = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fhjkfjice>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E90C5
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E90C5:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801E9195
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801E9195:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fifbkhfhg(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fifbkhfhg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fifbkhfhg snapshot_fifbkhfhg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fifbkhfhg>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E94A4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E94A4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fihfdkijh(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fihfdkijh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fihfdkijh snapshot_fihfdkijh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fihfdkijh>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fkbkbchgb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fkbkbchgb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fkbkbchgb snapshot_fkbkbchgb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fkbkbchgb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_fkjkijffg(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_fkjkijffg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_fkjkijffg snapshot_fkjkijffg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_fkjkijffg>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801E9AD6
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801E9AD6:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801E9BA6
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801E9BA6:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_gbchjfieb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_gbchjfieb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_gbchjfieb snapshot_gbchjfieb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_gbchjfieb>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_gciigkhbj(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_gciigkhbj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_gciigkhbj snapshot_gciigkhbj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_gciigkhbj>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EA076
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EA076:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801EA146
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801EA146:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_gdcffcfic(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_gdcffcfic was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_gdcffcfic snapshot_gdcffcfic = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_gdcffcfic>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EA422
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EA422:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_gfgdjegbe(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_gfgdjegbe was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_gfgdjegbe snapshot_gfgdjegbe = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_gfgdjegbe>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_gfkeekbkb(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_gfkeekbkb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_gfkeekbkb snapshot_gfkeekbkb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_gfkeekbkb>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EA825
        endif

		ProjectM.Network.Snapshot_TeamAllies item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EA825:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_gjdcjbkjj(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_gjdcjbkjj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_gjdcjbkjj snapshot_gjdcjbkjj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_gjdcjbkjj>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_gjgidfgeh(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_gjgidfgeh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_gjgidfgeh snapshot_gjgidfgeh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_gjgidfgeh>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_gjhkffbck(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_gjhkffbck was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_gjhkffbck snapshot_gjhkffbck = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_gjhkffbck>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EAFC5
        endif

		T item4 = .Item
		  = .

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EAFC5:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801EB09D
        endif

		T item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801EB09D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_gkbjigbhd(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_gkbjigbhd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_gkbjigbhd snapshot_gkbjigbhd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_gkbjigbhd>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EB3F8
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EB3F8:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801EB4C7
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801EB4C7:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801EB59D
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801EB59D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_hcccgghhj(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_hcccgghhj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_hcccgghhj snapshot_hcccgghhj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_hcccgghhj>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EB904
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EB904:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_hfjfeiijk(Unity.Entities.Entity snapshotEntity)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean != False)
            goto INSN_1801EB9FB
        endif

		UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_hfjfeiijk was missing it's SnapshotComponent.") //(Object message)
		return

		INSN_1801EB9FB:

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_hfjfeiijk snapshot_hfjfeiijk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_hfjfeiijk>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_hiffcedcd(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_hiffcedcd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_hiffcedcd snapshot_hiffcedcd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_hiffcedcd>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EBDB4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EBDB4:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801EBE85
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801EBE85:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_hikdcfgkb(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_hikdcfgkb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_hikdcfgkb snapshot_hikdcfgkb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_hikdcfgkb>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EC102
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EC102:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_hjecchefi(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_hjecchefi was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_hjecchefi snapshot_hjecchefi = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_hjecchefi>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EC426
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EC426:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801EC4F6
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801EC4F6:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_iddeebfkg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_iddeebfkg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_iddeebfkg snapshot_iddeebfkg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_iddeebfkg>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_iddhiekfi(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_iddhiekfi was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_iddhiekfi snapshot_iddhiekfi = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_iddhiekfi>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_idjfhgckc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_idjfhgckc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_idjfhgckc snapshot_idjfhgckc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_idjfhgckc>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_iefggiife(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_iefggiife was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_iefggiife snapshot_iefggiife = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_iefggiife>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ifdcckici(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ifdcckici was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ifdcckici snapshot_ifdcckici = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ifdcckici>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801ECDC5
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801ECDC5:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801ECE95
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length6 = .Length

		INSN_1801ECE95:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ihifecjeg(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ihifecjeg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ihifecjeg snapshot_ihifecjeg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ihifecjeg>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801ED195
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801ED195:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801ED265
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length6 = .Length

		INSN_1801ED265:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_iicekghif(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_iicekghif was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_iicekghif snapshot_iicekghif = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_iicekghif>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_iifbheddf(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_iifbheddf was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_iifbheddf snapshot_iifbheddf = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_iifbheddf>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801ED635
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801ED635:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ijebfjkkg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ijebfjkkg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ijebfjkkg snapshot_ijebfjkkg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ijebfjkkg>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ikdbdfbhk(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ikdbdfbhk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ikdbdfbhk snapshot_ikdbdfbhk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ikdbdfbhk>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EDCC4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EDCC4:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801EDD95
        endif

		ProjectM.Network.Snapshot_FollowerBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801EDD95:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ikdjdbhbb(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ikdjdbhbb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ikdjdbhbb snapshot_ikdjdbhbb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ikdjdbhbb>()
		System.Int64 local9 = 756

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int64 local14 = 757

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local17 = 758

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local20 = 759

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ikejdbedk(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ikejdbedk was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ikejdbedk snapshot_ikejdbedk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ikejdbedk>()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length
		ulong local14 = 0

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EE1F5
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local14 += 1

		System.Int32 length3 = .Length

		INSN_1801EE1F5:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801EE2C5
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local14 += 1

		System.Int32 length6 = .Length

		INSN_1801EE2C5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_ikfdidi(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_ikfdidi was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_ikfdidi snapshot_ikfdidi = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_ikfdidi>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EE677
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EE677:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801EE747
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801EE747:

		Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length7 = .Length

		.SetBufferLength()

		System.Int32 length8 = .Length

		if (length8 <= 0)
            goto INSN_1801EE81D
        endif

		T item8 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length9 = .Length

		INSN_1801EE81D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_jceehdeeh(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_jceehdeeh was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_jceehdeeh snapshot_jceehdeeh = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_jceehdeeh>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_jciigfkii(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_jciigfkii was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_jciigfkii snapshot_jciigfkii = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_jciigfkii>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EECC4
        endif

		T item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EECC4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_jigekbbhd(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_jigekbbhd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_jigekbbhd snapshot_jigekbbhd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_jigekbbhd>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_jjjcegjeg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_jjjcegjeg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_jjjcegjeg snapshot_jjjcegjeg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_jjjcegjeg>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_kbfkbbehd(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_kbfkbbehd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_kbfkbbehd snapshot_kbfkbbehd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_kbfkbbehd>()

		[instruction error - managed method being called is null]
		ulong local11 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EF295
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length3 = .Length

		INSN_1801EF295:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801EF365
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local11 += 1

		System.Int32 length6 = .Length

		INSN_1801EF365:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_kckddchkb(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_kckddchkb was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_kckddchkb snapshot_kckddchkb = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_kckddchkb>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EF686
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EF686:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801EF756
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801EF756:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_kdbikhddc(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_kdbikhddc was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_kdbikhddc snapshot_kdbikhddc = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_kdbikhddc>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_kdhdheib(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_kdhdheib was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_kdhdheib snapshot_kdhdheib = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_kdhdheib>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_kdjgjgjgj(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_kdjgjgjgj was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_kdjgjgjgj snapshot_kdjgjgjgj = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_kdjgjgjgj>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801EFD26
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801EFD26:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801EFDF6
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801EFDF6:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_kfkchgjdd(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_kfkchgjdd was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_kfkchgjdd snapshot_kfkchgjdd = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_kfkchgjdd>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_kibbfhkch(Unity.Entities.Entity snapshotEntity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_kibbfhkch was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_kibbfhkch snapshot_kibbfhkch = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_kibbfhkch>()

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		.SetBufferLength()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1801F02A5
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item4 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length3 = .Length

		INSN_1801F02A5:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		.SetBufferLength()

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1801F0375
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item6 = .Item

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		local12 += 1

		System.Int32 length6 = .Length

		INSN_1801F0375:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_kiighbfgg(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_kiighbfgg was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_kiighbfgg snapshot_kiighbfgg = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_kiighbfgg>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_kjghhffif(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_kjghhffif was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_kjghhffif snapshot_kjghhffif = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_kjghhffif>()
		System.Int64 local9 = 809

		[instruction error - managed method being called is null]
		ulong local12 = 0

		.AddOrUpdateComponentWeakRef()
		System.Int64 local14 = 810

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local17 = 811

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		System.Int64 local20 = 812

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void SetupWeakRefs_Snapshot_kkbdkefje(Unity.Entities.Entity snapshotEntity)

		System.Boolean boolean = .HasComponent(snapshotEntity) //(Entity entity)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Networked Object with SnapshotType Snapshot_kkbdkefje was missing it's SnapshotComponent.") //(Object message)
		    return
		endif
        

		ProjectM.Network.NetworkId item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		ProjectM.Network.Snapshot_kkbdkefje snapshot_kkbdkefje = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.Snapshot_kkbdkefje>()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void Execute()
		ulong local1 = 0

		if ( > local1)

		    this.RunForEntity()
		    local1 += 1
		    System.Int32 8 = 8
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotSystem/SetupWeakRefsJob
	System.Void RunForEntity(Unity.Entities.Entity snapshotEntity)

		ProjectM.Network.NetworkSnapshot item = .Item

		if (item <= 251)
		     += constant9

		    this.SetupWeakRefs_Snapshot_acbbbkhfijc(snapshotEntity) //(Entity snapshotEntity)
		    return

		    this.SetupWeakRefs_Snapshot_acbbdiefgbd()
		    return

		    this.SetupWeakRefs_Snapshot_acbbgiidegf()
		    return

		    this.SetupWeakRefs_Snapshot_acbfcjichfb()
		    return

		    this.SetupWeakRefs_Snapshot_acbgdcddbgg()
		    return

		    this.SetupWeakRefs_Snapshot_acbicfeedbb()
		    return

		    this.SetupWeakRefs_Snapshot_acbiddcjjid()
		    return

		    this.SetupWeakRefs_Snapshot_accbhjcjfki()
		    return

		    this.SetupWeakRefs_Snapshot_acchhgcjcbh()
		    return

		    this.SetupWeakRefs_Snapshot_acchibekekj()
		    return

		    this.SetupWeakRefs_Snapshot_acchjieeeic()
		    return

		    this.SetupWeakRefs_Snapshot_accjchjdbjk()
		    return

		    this.SetupWeakRefs_Snapshot_acdhdgfddec()
		    return

		    this.SetupWeakRefs_Snapshot_acdibjhbgdc()
		    return

		    this.SetupWeakRefs_Snapshot_acdjdjkckhd()
		    return

		    this.SetupWeakRefs_Snapshot_acdjighgcci()
		    return

		    this.SetupWeakRefs_Snapshot_acdkkhcbdcg()
		    return

		    this.SetupWeakRefs_Snapshot_acecggedbff()
		    return

		    this.SetupWeakRefs_Snapshot_aceehcgeedj()
		    return

		    this.SetupWeakRefs_Snapshot_acegbdcgkdf()
		    return

		    this.SetupWeakRefs_Snapshot_aceihfcgifd()
		    return

		    this.SetupWeakRefs_Snapshot_acekdgegehc()
		    return

		    this.SetupWeakRefs_Snapshot_acekjgheehk()
		    return

		    this.SetupWeakRefs_Snapshot_acfdjbbjgcc()
		    return

		    this.SetupWeakRefs_Snapshot_acffdcbcbhg()
		    return

		    this.SetupWeakRefs_Snapshot_acffkjdigeg()
		    return

		    this.SetupWeakRefs_Snapshot_acfhdekidie()
		    return

		    this.SetupWeakRefs_Snapshot_acfifekkjc()
		    return

		    this.SetupWeakRefs_Snapshot_acfikjcfik()
		    return

		    this.SetupWeakRefs_Snapshot_acfkffibjcb()
		    return

		    this.SetupWeakRefs_Snapshot_acfkidjgddc()
		    return

		    this.SetupWeakRefs_Snapshot_acgbiiekebj()
		    return

		    this.SetupWeakRefs_Snapshot_acgchdfhdbe()
		    return

		    this.SetupWeakRefs_Snapshot_acgdheedfjf()
		    return

		    this.SetupWeakRefs_Snapshot_acgfefhihji()
		    return

		    this.SetupWeakRefs_Snapshot_acggfcbekbj()
		    return

		    this.SetupWeakRefs_Snapshot_acggiegdeeh()
		    return

		    this.SetupWeakRefs_Snapshot_acgiefhffcg()
		    return

		    this.SetupWeakRefs_Snapshot_acgiifkebgg()
		    return

		    this.SetupWeakRefs_Snapshot_achcbdhidik()
		    return

		    this.SetupWeakRefs_Snapshot_achdjgjdgkk()
		    return

		    this.SetupWeakRefs_Snapshot_achfcefeheb()
		    return

		    this.SetupWeakRefs_Snapshot_achhgjihdbi()
		    return

		    this.SetupWeakRefs_Snapshot_achiciebgd()
		    return

		    this.SetupWeakRefs_Snapshot_achjkdcbged()
		    return

		    this.SetupWeakRefs_Snapshot_achjkedegdi()
		    return

		    this.SetupWeakRefs_Snapshot_acicgdceicd()
		    return

		    this.SetupWeakRefs_Snapshot_acifkidfebh()
		    return

		    this.SetupWeakRefs_Snapshot_acigkbdedfb()
		    return

		    this.SetupWeakRefs_Snapshot_acihcehbbb()
		    return

		    this.SetupWeakRefs_Snapshot_acihijhigic()
		    return

		    this.SetupWeakRefs_Snapshot_aciibfcbfdb()
		    return

		    this.SetupWeakRefs_Snapshot_acikghjjgki()
		    return

		    this.SetupWeakRefs_Snapshot_acjjbjckbif()
		    return

		    this.SetupWeakRefs_Snapshot_acjjfhbcfib()
		    return

		    this.SetupWeakRefs_Snapshot_ackbhgekeci()
		    return

		    this.SetupWeakRefs_Snapshot_ackchfegcjc()
		    return

		    this.SetupWeakRefs_Snapshot_ackebkbdbjj()
		    return

		    this.SetupWeakRefs_Snapshot_ackedfddchd()
		    return

		    this.SetupWeakRefs_Snapshot_ackffdikde()
		    return

		    this.SetupWeakRefs_Snapshot_ackjbcfijee()
		    return

		    this.SetupWeakRefs_Snapshot_ackkecjdkk()
		    return

		    this.SetupWeakRefs_Snapshot_adbbickeikd()
		    return

		    this.SetupWeakRefs_Snapshot_adbbihgbbcd()
		    return

		    this.SetupWeakRefs_Snapshot_adbcfbdeged()
		    return

		    this.SetupWeakRefs_Snapshot_adbfkjhfcjd()
		    return

		    this.SetupWeakRefs_Snapshot_adbgiccjej()
		    return

		    this.SetupWeakRefs_Snapshot_adbhchjbgek()
		    return

		    this.SetupWeakRefs_Snapshot_adbijghdjjj()
		    return

		    this.SetupWeakRefs_Snapshot_adbjcebiefe()
		    return

		    this.SetupWeakRefs_Snapshot_adbkeikkjje()
		    return

		    this.SetupWeakRefs_Snapshot_adccijgghib()
		    return

		    this.SetupWeakRefs_Snapshot_adceikdejbj()
		    return

		    this.SetupWeakRefs_Snapshot_adcffihkckj()
		    return

		    this.SetupWeakRefs_Snapshot_adekhbkfjb()
		    return

		    this.SetupWeakRefs_Snapshot_adgbkkgkkc()
		    return

		    this.SetupWeakRefs_Snapshot_adgeikeeie()
		    return

		    this.SetupWeakRefs_Snapshot_adibhfhhkg()
		    return

		    this.SetupWeakRefs_Snapshot_adicijbhif()
		    return

		    this.SetupWeakRefs_Snapshot_adkecehjdk()
		    return

		    this.SetupWeakRefs_Snapshot_aebfefikfc()
		    return

		    this.SetupWeakRefs_Snapshot_aefjjgjbke()
		    return

		    this.SetupWeakRefs_Snapshot_aegjbedggh()
		    return

		    this.SetupWeakRefs_Snapshot_aehjcdjkif()
		    return

		    this.SetupWeakRefs_Snapshot_afbccdjefd()
		    return

		    this.SetupWeakRefs_Snapshot_afdgigchdc()
		    return

		    this.SetupWeakRefs_Snapshot_afghjhgcgk()
		    return

		    this.SetupWeakRefs_Snapshot_afjikicbgg()
		    return

		    this.SetupWeakRefs_Snapshot_afkfkjibhc()
		    return

		    this.SetupWeakRefs_Snapshot_agcdcgkeec()
		    return

		    this.SetupWeakRefs_Snapshot_ageibdbfgh()
		    return

		    this.SetupWeakRefs_Snapshot_agfgchgici()
		    return

		    this.SetupWeakRefs_Snapshot_aghhkgkfc()
		    return

		    this.SetupWeakRefs_Snapshot_aghifcfffi()
		    return

		    this.SetupWeakRefs_Snapshot_agijkdicg()
		    return

		    this.SetupWeakRefs_Snapshot_agjkgikkig()
		    return

		    this.SetupWeakRefs_Snapshot_agkckkkggd()
		    return

		    this.SetupWeakRefs_Snapshot_ahdjiiciii()
		    return

		    this.SetupWeakRefs_Snapshot_ahfefkecik()
		    return

		    this.SetupWeakRefs_Snapshot_ahigebidif()
		    return

		    this.SetupWeakRefs_Snapshot_ahkijdhjcb()
		    return

		    this.SetupWeakRefs_Snapshot_aibekkdcci()
		    return

		    this.SetupWeakRefs_Snapshot_aicgdjfcgb()
		    return

		    this.SetupWeakRefs_Snapshot_aiebecdijh()
		    return

		    this.SetupWeakRefs_Snapshot_aiegffgeig()
		    return

		    this.SetupWeakRefs_Snapshot_aieikfcbfb()
		    return

		    this.SetupWeakRefs_Snapshot_aigckchgfh()
		    return

		    this.SetupWeakRefs_Snapshot_aijfkbhbe()
		    return

		    this.SetupWeakRefs_Snapshot_ajbcdehdej()
		    return

		    this.SetupWeakRefs_Snapshot_ajbkbbebbh()
		    return

		    this.SetupWeakRefs_Snapshot_ajcejdgdjc()
		    return

		    this.SetupWeakRefs_Snapshot_ajchjhccfg()
		    return

		    this.SetupWeakRefs_Snapshot_ajefcdjgkj()
		    return

		    this.SetupWeakRefs_Snapshot_ajghhigdb()
		    return

		    this.SetupWeakRefs_Snapshot_ajgkhchijb()
		    return

		    this.SetupWeakRefs_Snapshot_ajkjfhhcgb()
		    return

		    this.SetupWeakRefs_Snapshot_akdddhikjj()
		    return

		    this.SetupWeakRefs_Snapshot_akdhbfiiid()
		    return

		    this.SetupWeakRefs_Snapshot_akeecccfhj()
		    return

		    this.SetupWeakRefs_Snapshot_akfbbffjcg()
		    return

		    this.SetupWeakRefs_Snapshot_akfbhccbb()
		    return

		    this.SetupWeakRefs_Snapshot_akfjgghjgf()
		    return

		    this.SetupWeakRefs_Snapshot_akhiekbd()
		    return

		    this.SetupWeakRefs_Snapshot_cbffeddche()
		    return

		    this.SetupWeakRefs_Snapshot_cbgbkckhck()
		    return

		    this.SetupWeakRefs_Snapshot_cbggkebbfk()
		    return

		    this.SetupWeakRefs_Snapshot_cbhgjekbkj()
		    return

		    this.SetupWeakRefs_Snapshot_cbigbbcgb()
		    return

		    this.SetupWeakRefs_Snapshot_cbkfhfcjb()
		    return

		    this.SetupWeakRefs_Snapshot_ccbfibgeci()
		    return

		    this.SetupWeakRefs_Snapshot_ccbgkdfjhj()
		    return

		    this.SetupWeakRefs_Snapshot_cccffebffc()
		    return

		    this.SetupWeakRefs_Snapshot_cccggcfdkg()
		    return

		    this.SetupWeakRefs_Snapshot_ccejifhghg()
		    return

		    this.SetupWeakRefs_Snapshot_ccgjgbjcgi()
		    return

		    this.SetupWeakRefs_Snapshot_cdciecbgkc()
		    return

		    this.SetupWeakRefs_Snapshot_cdhedjebbe()
		    return

		    this.SetupWeakRefs_Snapshot_cdidfjjidb()
		    return

		    this.SetupWeakRefs_Snapshot_cdifbbjkjh()
		    return

		    this.SetupWeakRefs_Snapshot_cdkiedkibh()
		    return

		    this.SetupWeakRefs_Snapshot_cechbcjbje()
		    return

		    this.SetupWeakRefs_Snapshot_cechggbfcg()
		    return

		    this.SetupWeakRefs_Snapshot_ceecjebgfd()
		    return

		    this.SetupWeakRefs_Snapshot_cejhdeejck()
		    return

		    this.SetupWeakRefs_Snapshot_cfbehkkhkj()
		    return

		    this.SetupWeakRefs_Snapshot_cfcfjiceg()
		    return

		    this.SetupWeakRefs_Snapshot_cfedcgehh()
		    return

		    this.SetupWeakRefs_Snapshot_cfgkbcdgkk()
		    return

		    this.SetupWeakRefs_Snapshot_cfhbdjggdi()
		    return

		    this.SetupWeakRefs_Snapshot_cfiggjfcfh()
		    return

		    this.SetupWeakRefs_Snapshot_cfjkiefeik()
		    return

		    this.SetupWeakRefs_Snapshot_cfkdeghg()
		    return

		    this.SetupWeakRefs_Snapshot_cgbbhfbgbj()
		    return

		    this.SetupWeakRefs_Snapshot_cgbeibighh()
		    return

		    this.SetupWeakRefs_Snapshot_cgfegcbcgd()
		    return

		    this.SetupWeakRefs_Snapshot_cghhdebggi()
		    return

		    this.SetupWeakRefs_Snapshot_chbdcdeiic()
		    return

		    this.SetupWeakRefs_Snapshot_chdckkkgkg()
		    return

		    this.SetupWeakRefs_Snapshot_chgdchcfjc()
		    return

		    this.SetupWeakRefs_Snapshot_chiffhjbee()
		    return

		    this.SetupWeakRefs_Snapshot_cifcegckhg()
		    return

		    this.SetupWeakRefs_Snapshot_ciiecghfjk()
		    return

		    this.SetupWeakRefs_Snapshot_cjbcjhhgke()
		    return

		    this.SetupWeakRefs_Snapshot_cjbjeehdbk()
		    return

		    this.SetupWeakRefs_Snapshot_cjdgbjhdic()
		    return

		    this.SetupWeakRefs_Snapshot_cjdgkfhfeb()
		    return

		    this.SetupWeakRefs_Snapshot_cjfdcbgfgj()
		    return

		    this.SetupWeakRefs_Snapshot_cjfgbibcig()
		    return

		    this.SetupWeakRefs_Snapshot_cjfgijjddg()
		    return

		    this.SetupWeakRefs_Snapshot_cjgbfhfgef()
		    return

		    this.SetupWeakRefs_Snapshot_cjgjikgcie()
		    return

		    this.SetupWeakRefs_Snapshot_cjhfgieeig()
		    return

		    this.SetupWeakRefs_Snapshot_cjihkhbkkc()
		    return

		    this.SetupWeakRefs_Snapshot_cjjjckihek()
		    return

		    this.SetupWeakRefs_Snapshot_ckdhkjjkji()
		    return

		    this.SetupWeakRefs_Snapshot_ckheegjcde()
		    return

		    this.SetupWeakRefs_Snapshot_ckjgccefff()
		    return

		    this.SetupWeakRefs_Snapshot_ckkddehif()
		    return

		    this.SetupWeakRefs_Snapshot_dbedicfecc()
		    return

		    this.SetupWeakRefs_Snapshot_dbfehhjdb()
		    return

		    this.SetupWeakRefs_Snapshot_dbgdcfkhc()
		    return

		    this.SetupWeakRefs_Snapshot_dbjjcgeeki()
		    return

		    this.SetupWeakRefs_Snapshot_dcbchkibhk()
		    return

		    this.SetupWeakRefs_Snapshot_dcdjbbkec()
		    return

		    this.SetupWeakRefs_Snapshot_dcebfkhcgc()
		    return

		    this.SetupWeakRefs_Snapshot_dcecciefge()
		    return

		    this.SetupWeakRefs_Snapshot_dcfehdgdkj()
		    return

		    this.SetupWeakRefs_Snapshot_dcfggigcfi()
		    return

		    this.SetupWeakRefs_Snapshot_ddgcjciic()
		    return

		    this.SetupWeakRefs_Snapshot_dfcjdjkjk()
		    return

		    this.SetupWeakRefs_Snapshot_djigibich()
		    return

		    this.SetupWeakRefs_Snapshot_edfkjgfch()
		    return

		    this.SetupWeakRefs_Snapshot_egchihjdg()
		    return

		    this.SetupWeakRefs_Snapshot_egdbjcibf()
		    return

		    this.SetupWeakRefs_Snapshot_ehkcekjii()
		    return

		    this.SetupWeakRefs_Snapshot_eiehjkdd()
		    return

		    this.SetupWeakRefs_Snapshot_fccebbghc()
		    return

		    this.SetupWeakRefs_Snapshot_fdjggbfcb()
		    return

		    this.SetupWeakRefs_Snapshot_fdkkidgb()
		    return

		    this.SetupWeakRefs_Snapshot_fekcijijf()
		    return

		    this.SetupWeakRefs_Snapshot_fekfghdhf()
		    return

		    this.SetupWeakRefs_Snapshot_fgcbdbbid()
		    return

		    this.SetupWeakRefs_Snapshot_fgfeedggj()
		    return



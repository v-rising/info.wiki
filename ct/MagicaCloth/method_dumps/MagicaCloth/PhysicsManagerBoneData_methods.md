Type: PhysicsManagerBoneData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Boolean get_hasBoneChanged()
		System.Boolean hasBoneChanged = this.<hasBoneChanged>k__BackingField
		return hasBoneChanged



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void set_hasBoneChanged(System.Boolean value)
		this.<hasBoneChanged>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	UnityEngine.Profiling.CustomSampler get_SamplerReadBoneScale()
		UnityEngine.Profiling.CustomSampler SamplerReadBoneScale = this.<SamplerReadBoneScale>k__BackingField
		return SamplerReadBoneScale



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void set_SamplerReadBoneScale(UnityEngine.Profiling.CustomSampler value)
		this.<SamplerReadBoneScale>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void Create()
		MagicaCloth.FixedTransformAccessArray fixedTransformAccessArray = new MagicaCloth.FixedTransformAccessArray()
		System.Int32 -1 = 4294967295

		fixedTransformAccessArray..ctor(-1) //(Int32 desiredJobCount)
		this.boneList = fixedTransformAccessArray
		MagicaCloth.FixedNativeList`1<System.Byte> fixedNativeList = new MagicaCloth.FixedNativeList`1<System.Byte>()

		fixedNativeList..ctor()
		this.boneFlagList = fixedNativeList
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> fixedNativeList2 = new MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3>()

		fixedNativeList2..ctor()
		this.bonePosList = fixedNativeList2
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> fixedNativeList3 = new MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion>()

		fixedNativeList3..ctor()
		this.boneRotList = fixedNativeList3
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> fixedNativeList4 = new MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3>()

		fixedNativeList4..ctor()
		this.boneSclList = fixedNativeList4
		MagicaCloth.FixedNativeList`1<System.Int32> fixedNativeList5 = new MagicaCloth.FixedNativeList`1<System.Int32>()

		fixedNativeList5..ctor()
		this.boneParentIndexList = fixedNativeList5
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> fixedNativeList6 = new MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3>()

		fixedNativeList6..ctor()
		this.basePosList = fixedNativeList6
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> fixedNativeList7 = new MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion>()

		fixedNativeList7..ctor()
		this.baseRotList = fixedNativeList7
		MagicaCloth.FixedNativeList`1<System.Int16> fixedNativeList8 = new MagicaCloth.FixedNativeList`1<System.Int16>()

		fixedNativeList8..ctor()
		this.boneUnityPhysicsList = fixedNativeList8
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> fixedNativeList9 = new MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3>()

		fixedNativeList9..ctor()
		this.futurePosList = fixedNativeList9
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> fixedNativeList10 = new MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion>()

		fixedNativeList10..ctor()
		this.futureRotList = fixedNativeList10
		MagicaCloth.FixedTransformAccessArray fixedTransformAccessArray2 = new MagicaCloth.FixedTransformAccessArray()
		System.Int32 -1 = 4294967295

		fixedTransformAccessArray2..ctor(-1) //(Int32 desiredJobCount)
		this.restoreBoneList = fixedTransformAccessArray2
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> fixedNativeList11 = new MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3>()

		fixedNativeList11..ctor()
		this.restoreBoneLocalPosList = fixedNativeList11
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> fixedNativeList12 = new MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion>()

		fixedNativeList12..ctor()
		this.restoreBoneLocalRotList = fixedNativeList12
		MagicaCloth.FixedNativeList`1<System.Int32> fixedNativeList13 = new MagicaCloth.FixedNativeList`1<System.Int32>()

		fixedNativeList13..ctor()
		this.restoreBoneIndexList = fixedNativeList13
		MagicaCloth.FixedTransformAccessArray fixedTransformAccessArray3 = new MagicaCloth.FixedTransformAccessArray()
		System.Int32 -1 = 4294967295

		fixedTransformAccessArray3..ctor(-1) //(Int32 desiredJobCount)
		this.writeBoneList = fixedTransformAccessArray3
		MagicaCloth.FixedNativeList`1<System.Int32> fixedNativeList14 = new MagicaCloth.FixedNativeList`1<System.Int32>()

		fixedNativeList14..ctor()
		this.writeBoneIndexList = fixedNativeList14
		MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> exNativeMultiHashMap = new MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32>()

		exNativeMultiHashMap..ctor()
		this.writeBoneParticleIndexMap = exNativeMultiHashMap
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> fixedNativeList15 = new MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3>()

		fixedNativeList15..ctor()
		this.writeBonePosList = fixedNativeList15
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> fixedNativeList16 = new MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion>()

		fixedNativeList16..ctor()
		this.writeBoneRotList = fixedNativeList16
		ulong local25 = 0

		UnityEngine.Profiling.CustomSampler customSampler = UnityEngine.Profiling.CustomSampler.Create("ReadBoneScale", local25) //(String name, Boolean collectGpuData)
		this.<SamplerReadBoneScale>k__BackingField = customSampler



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void Dispose()
		MagicaCloth.FixedTransformAccessArray boneList = this.boneList

		if (boneList != 0)

		    boneList.Dispose()
		    MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList = this.boneFlagList

		    boneFlagList.Dispose()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> bonePosList = this.bonePosList

		    bonePosList.Dispose()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> boneRotList = this.boneRotList

		    boneRotList.Dispose()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = this.boneSclList

		    boneSclList.Dispose()
		    MagicaCloth.FixedNativeList`1<System.Int32> boneParentIndexList = this.boneParentIndexList

		    boneParentIndexList.Dispose()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> basePosList = this.basePosList

		    basePosList.Dispose()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> baseRotList = this.baseRotList

		    baseRotList.Dispose()
		    MagicaCloth.FixedNativeList`1<System.Int16> boneUnityPhysicsList = this.boneUnityPhysicsList

		    boneUnityPhysicsList.Dispose()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> futurePosList = this.futurePosList

		    futurePosList.Dispose()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> futureRotList = this.futureRotList

		    futureRotList.Dispose()
		    MagicaCloth.FixedTransformAccessArray restoreBoneList = this.restoreBoneList

		    restoreBoneList.Dispose()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> restoreBoneLocalPosList = this.restoreBoneLocalPosList

		    restoreBoneLocalPosList.Dispose()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> restoreBoneLocalRotList = this.restoreBoneLocalRotList

		    restoreBoneLocalRotList.Dispose()
		    MagicaCloth.FixedNativeList`1<System.Int32> restoreBoneIndexList = this.restoreBoneIndexList

		    restoreBoneIndexList.Dispose()
		    MagicaCloth.FixedTransformAccessArray writeBoneList = this.writeBoneList

		    writeBoneList.Dispose()
		    MagicaCloth.FixedNativeList`1<System.Int32> writeBoneIndexList = this.writeBoneIndexList

		    writeBoneIndexList.Dispose()
		    MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> writeBoneParticleIndexMap = this.writeBoneParticleIndexMap

		    writeBoneParticleIndexMap.Dispose()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> writeBonePosList = this.writeBonePosList

		    writeBonePosList.Dispose()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> writeBoneRotList = this.writeBoneRotList

		    writeBoneRotList.Dispose()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Int32 AddRestoreBone(UnityEngine.Transform target, Unity.Mathematics.float3 lpos, Unity.Mathematics.quaternion lrot, System.Int32 boneIndex)
		MagicaCloth.FixedTransformAccessArray restoreBoneList = this.restoreBoneList

		System.Boolean boolean = restoreBoneList.Exist(target) //(Transform element)
		MagicaCloth.FixedTransformAccessArray restoreBoneList2 = this.restoreBoneList

		if (boolean == False)

		    System.Int32 int32 = restoreBoneList2.Add(target) //(Transform element)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> restoreBoneLocalPosList = this.restoreBoneLocalPosList
		    System.Single single = lpos.z

		    System.Int32 int322 = restoreBoneLocalPosList.Add()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> restoreBoneLocalRotList = this.restoreBoneLocalRotList

		    System.Int32 int323 = restoreBoneLocalRotList.Add()
		    MagicaCloth.FixedNativeList`1<System.Int32> restoreBoneIndexList = this.restoreBoneIndexList

		    System.Int32 int324 = restoreBoneIndexList.Add()
		    this.<hasBoneChanged>k__BackingField = True
		else

		    System.Int32 int325 = restoreBoneList2.Add(target) //(Transform element)
		endif
        
		return int325
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void RemoveRestoreBone(System.Int32 restoreBoneIndex)
		MagicaCloth.FixedTransformAccessArray restoreBoneList = this.restoreBoneList

		restoreBoneList.Remove(restoreBoneIndex) //(Int32 index)
		MagicaCloth.FixedTransformAccessArray restoreBoneList2 = this.restoreBoneList

		System.Boolean boolean = restoreBoneList2.Exist(restoreBoneIndex) //(Int32 index)

		if (boolean == False)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> restoreBoneLocalPosList = this.restoreBoneLocalPosList

		    restoreBoneLocalPosList.Remove(restoreBoneIndex) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> restoreBoneLocalRotList = this.restoreBoneLocalRotList

		    restoreBoneLocalRotList.Remove(restoreBoneIndex) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<System.Int32> restoreBoneIndexList = this.restoreBoneIndexList

		    restoreBoneIndexList.Remove(restoreBoneIndex) //(Int32 index)
		    this.<hasBoneChanged>k__BackingField = True
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Int32 get_RestoreBoneCount()
		MagicaCloth.FixedTransformAccessArray restoreBoneList = this.restoreBoneList

		System.Int32 count = restoreBoneList.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Int32 AddBone(UnityEngine.Transform target, System.Int32 pindex, System.Boolean addParent)
		MagicaCloth.FixedTransformAccessArray boneList = this.boneList

		System.Boolean boolean = boneList.Exist(target) //(Transform element)

		if (boolean == False)
		      = .
		    MagicaCloth.FixedTransformAccessArray boneList2 = this.boneList
		    Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		    System.Int32 int32 = boneList2.Add(target) //(Transform element)
		    MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList = this.boneFlagList

		    System.Int32 int322 = boneFlagList.Add({'1' (constant value of type System.Byte)}) //(T element)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> bonePosList = this.bonePosList

		    System.Int32 int323 = bonePosList.Add()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> boneRotList = this.boneRotList

		    System.Int32 int324 = boneRotList.Add(identity) //(T element)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = this.boneSclList
		      = .

		    System.Int32 int325 = boneSclList.Add()
		    MagicaCloth.FixedNativeList`1<System.Int32> boneParentIndexList = this.boneParentIndexList

		    if (addParent == False)
		    else
		        MagicaCloth.FixedTransformAccessArray boneList3 = this.boneList

		        UnityEngine.Transform parent = target.parent

		        System.Int32 index = boneList3.GetIndex(parent) //(Transform element)
		    endif
            

		    System.Int32 int326 = boneParentIndexList.Add(index) //(T element)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> basePosList = this.basePosList

		    System.Int32 int327 = basePosList.Add()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> baseRotList = this.baseRotList

		    System.Int32 int328 = baseRotList.Add(identity) //(T element)
		    MagicaCloth.FixedNativeList`1<System.Int16> boneUnityPhysicsList = this.boneUnityPhysicsList
		    ulong local32 = 0

		    System.Int32 int329 = boneUnityPhysicsList.Add(local32) //(T element)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> futurePosList = this.futurePosList

		    System.Int32 int3210 = futurePosList.Add()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> futureRotList = this.futureRotList

		    System.Int32 int3211 = futureRotList.Add(identity) //(T element)
		    this.<hasBoneChanged>k__BackingField = True
		else
		    MagicaCloth.FixedTransformAccessArray boneList4 = this.boneList

		    System.Int32 int3212 = boneList4.Add(target) //(Transform element)

		    if (addParent != False)
		        MagicaCloth.FixedNativeList`1<System.Int32> boneParentIndexList2 = this.boneParentIndexList

		        System.Int32 item = boneParentIndexList2.Item
		        MagicaCloth.FixedNativeList`1<System.Int32> boneParentIndexList3 = this.boneParentIndexList
		        MagicaCloth.FixedTransformAccessArray boneList5 = this.boneList

		        UnityEngine.Transform parent2 = target.parent

		        System.Int32 index2 = boneList5.GetIndex(parent2) //(Transform element)

		        boneParentIndexList3.set_Item(int3212, index2) //(Int32 index, T value)
		    endif
            
		    MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList2 = this.boneFlagList

		    System.Int32 int3213 = boneFlagList2.Add({'1' (constant value of type System.Byte)}) //(T element)
		endif
        
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> boneToWriteIndexDict = this.boneToWriteIndexDict
		throw new System.NullReferenceException()

		if (local52 != 0)
            goto INSN_1836C84A5
        endif
		MagicaCloth.FixedTransformAccessArray writeBoneList = this.writeBoneList

		System.Boolean boolean2 = writeBoneList.Exist(target) //(Transform element)
		MagicaCloth.FixedTransformAccessArray writeBoneList2 = this.writeBoneList

		if (boolean2 != False)
            goto INSN_1836C8430
        endif

		System.Int32 int3214 = writeBoneList2.Add(target) //(Transform element)
		MagicaCloth.FixedNativeList`1<System.Int32> writeBoneIndexList = this.writeBoneIndexList
		System.Int32 local60 = int3212 + 1

		System.Int32 int3215 = writeBoneIndexList.Add(local60) //(T element)
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> writeBonePosList = this.writeBonePosList
		  = .

		System.Int32 int3216 = writeBonePosList.Add()
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> writeBoneRotList = this.writeBoneRotList
		Unity.Mathematics.quaternion identity2 = Unity.Mathematics.quaternion.identity

		System.Int32 int3217 = writeBoneRotList.Add(identity2) //(T element)
		this.<hasBoneChanged>k__BackingField = True

		INSN_1836C8430:

		System.Int32 int3218 = writeBoneRotList.Add(target) //(Transform element)
		MagicaCloth.FixedTransformAccessArray writeBoneList3 = this.writeBoneList

		System.Int32 index3 = writeBoneList3.GetIndex(target) //(Transform element)
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> boneToWriteIndexDict2 = this.boneToWriteIndexDict
		throw new System.NullReferenceException()
		MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> writeBoneParticleIndexMap = this.writeBoneParticleIndexMap
		index3 = pindex
		int3212 = index3

		writeBoneParticleIndexMap.Add(int3212, index3) //(TKey key, TValue value)

		INSN_1836C84A5:

		System.String name = index3.name

		System.String string = System.String.Concat("[", name, "] is already registered as a write bone.") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogWarning(string) //(Object message)
		return int3212
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Boolean RemoveBone(System.Int32 boneIndex, System.Int32 pindex)
		MagicaCloth.FixedTransformAccessArray boneList = this.boneList
		ulong local4 = 0

		boneList.Remove(boneIndex) //(Int32 index)
		MagicaCloth.FixedTransformAccessArray boneList2 = this.boneList

		System.Boolean boolean = boneList2.Exist(boneIndex) //(Int32 index)

		if (boolean == False)
		    MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList = this.boneFlagList

		    boneFlagList.Remove(boneIndex) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> bonePosList = this.bonePosList

		    bonePosList.Remove(boneIndex) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> boneRotList = this.boneRotList

		    boneRotList.Remove(boneIndex) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = this.boneSclList

		    boneSclList.Remove(boneIndex) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<System.Int32> boneParentIndexList = this.boneParentIndexList

		    boneParentIndexList.Remove(boneIndex) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> basePosList = this.basePosList

		    basePosList.Remove(boneIndex) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> baseRotList = this.baseRotList

		    baseRotList.Remove(boneIndex) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<System.Int16> boneUnityPhysicsList = this.boneUnityPhysicsList

		    boneUnityPhysicsList.Remove(boneIndex) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> futurePosList = this.futurePosList

		    futurePosList.Remove(boneIndex) //(Int32 index)
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> futureRotList = this.futureRotList

		    futureRotList.Remove(boneIndex) //(Int32 index)
		    this.<hasBoneChanged>k__BackingField = True
		endif
        
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> boneToWriteIndexDict = this.boneToWriteIndexDict
		throw new System.NullReferenceException()

		if (local20 == 0)
            goto INSN_1836C9DEA
        endif
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> boneToWriteIndexDict2 = this.boneToWriteIndexDict

		System.Int32 item = boneToWriteIndexDict2.Item
		MagicaCloth.FixedTransformAccessArray writeBoneList = this.writeBoneList
		boneIndex = item

		writeBoneList.Remove(boneIndex) //(Int32 index)
		MagicaCloth.FixedNativeList`1<System.Int32> writeBoneIndexList = this.writeBoneIndexList
		boneIndex = item

		writeBoneIndexList.Remove(boneIndex) //(Int32 index)
		MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> writeBoneParticleIndexMap = this.writeBoneParticleIndexMap
		boneIndex = item

		writeBoneParticleIndexMap.Remove(boneIndex, pindex) //(TKey key, TValue value)
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> writeBonePosList = this.writeBonePosList
		boneIndex = item

		writeBonePosList.Remove(boneIndex) //(Int32 index)
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> writeBoneRotList = this.writeBoneRotList
		boneIndex = item

		writeBoneRotList.Remove(boneIndex) //(Int32 index)
		MagicaCloth.FixedTransformAccessArray writeBoneList2 = this.writeBoneList
		this.<hasBoneChanged>k__BackingField = True
		boneIndex = item

		System.Boolean boolean2 = writeBoneList2.Exist(boneIndex) //(Int32 index)

		if (boolean2 != False)
            goto INSN_1836C9DEA
        endif
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> boneToWriteIndexDict3 = this.boneToWriteIndexDict

		System.Boolean boolean3 = boneToWriteIndexDict3.Remove(boneIndex) //(TKey key)

		INSN_1836C9DEA:
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void ChangeUnityPhysicsCount(System.Int32 boneIndex, System.Boolean sw)
		MagicaCloth.FixedNativeList`1<System.Int16> boneUnityPhysicsList = this.boneUnityPhysicsList

		System.Int16 item = boneUnityPhysicsList.Item
		sw += sw
		sw += item

		boneUnityPhysicsList.set_Item(boneIndex, sw) //(Int32 index, T value)
		MagicaCloth.FixedNativeList`1<System.Int16> boneUnityPhysicsList2 = this.boneUnityPhysicsList

		System.Int16 item2 = boneUnityPhysicsList2.Item

		UnityEngine.Debug.Assert()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void ResetFuturePrediction(System.Int32 boneIndex)
		MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList = this.boneFlagList

		System.Byte item = boneFlagList.Item
		MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList2 = this.boneFlagList

		boneFlagList2.set_Item(boneIndex, item) //(Int32 index, T value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Int32 get_ReadBoneCount()
		MagicaCloth.FixedTransformAccessArray boneList = this.boneList

		System.Int32 count = boneList.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Int32 get_WriteBoneCount()
		MagicaCloth.FixedTransformAccessArray writeBoneList = this.writeBoneList

		System.Int32 count = writeBoneList.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void ResetBoneFromTransform(System.Boolean fixedUpdate)
		MagicaCloth.FixedTransformAccessArray restoreBoneList = this.restoreBoneList

		System.Int32 count = restoreBoneList.Count

		if (count > 0)
		    ulong local5 = 0
		    MagicaCloth.FixedNativeList`1<System.Int16> boneUnityPhysicsList = this.boneUnityPhysicsList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = boneUnityPhysicsList.nativeArray0
		    MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList = this.boneFlagList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = boneFlagList.nativeArray0
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> restoreBoneLocalPosList = this.restoreBoneLocalPosList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = restoreBoneLocalPosList.nativeArray0
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> restoreBoneLocalRotList = this.restoreBoneLocalRotList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = restoreBoneLocalRotList.nativeArray0
		    MagicaCloth.FixedNativeList`1<System.Int32> restoreBoneIndexList = this.restoreBoneIndexList
		    Unity.Collections.NativeArray`1<T> nativeArray05 = restoreBoneIndexList.nativeArray0
		    MagicaCloth.MagicaPhysicsManager manager = this.manager

		    MagicaCloth.PhysicsManagerCompute compute = manager.Compute
		    MagicaCloth.FixedTransformAccessArray restoreBoneList2 = this.restoreBoneList
		    MagicaCloth.MagicaPhysicsManager manager2 = this.manager

		    MagicaCloth.PhysicsManagerCompute compute2 = manager2.Compute

		    Unity.Jobs.JobHandle jobHandle = UnityEngine.Jobs.IJobParallelForTransformExtensions.Schedule<MagicaCloth.PhysicsManagerBoneData/RestoreBoneJob>()
		    compute.jobHandle = constant27
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void ReadBoneFromTransform()
		MagicaCloth.FixedTransformAccessArray boneList = this.boneList

		System.Int32 count = boneList.Count

		if (count > 0)
		    MagicaCloth.MagicaPhysicsManager manager = this.manager
		    MagicaCloth.UpdateTimeManager updateTime = manager.updateTime

		    System.Boolean isDelay = updateTime.IsDelay

		    if (isDelay == False)
                goto INSN_1836C97CA
            endif
		    System.Single futurePredictionRate = updateTime.futurePredictionRate

		    System.Single deltaTime = updateTime.DeltaTime

		    if (deltaTime > 9.999999974752427E-07)

		        System.Single averageDeltaTime = updateTime.AverageDeltaTime

		        System.Single deltaTime2 = updateTime.DeltaTime
		        ulong local16 = 0
		        deltaTime2 = averageDeltaTime

		        System.Single single = Unity.Mathematics.math.clamp(deltaTime2, local16, null) //(Single x, Single a, Single b)
		    else
		        ulong local20 = 0
		    endif
            
		    System.Int32 fixedUpdateCount = updateTime.fixedUpdateCount

		    if (fixedUpdateCount <= 0)
                goto INSN_1836C95D7
            endif

		    INSN_1836C95D7:
		    ulong local22 = 0
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> bonePosList = this.bonePosList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = bonePosList.nativeArray0
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> boneRotList = this.boneRotList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = boneRotList.nativeArray0
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = this.boneSclList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = boneSclList.nativeArray0
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> basePosList = this.basePosList
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> baseRotList = this.baseRotList
		    MagicaCloth.FixedNativeList`1<System.Int16> boneUnityPhysicsList = this.boneUnityPhysicsList
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> futurePosList = this.futurePosList
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> futureRotList = this.futureRotList
		    MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList = this.boneFlagList
		    MagicaCloth.MagicaPhysicsManager manager2 = this.manager

		    MagicaCloth.PhysicsManagerCompute compute = manager2.Compute
		    MagicaCloth.FixedTransformAccessArray boneList2 = this.boneList
		    MagicaCloth.MagicaPhysicsManager manager3 = this.manager

		    MagicaCloth.PhysicsManagerCompute compute2 = manager3.Compute
		    Unity.Jobs.JobHandle jobHandle = compute2.jobHandle
		    manager3. = jobHandle
		    manager3.m_CachedPtr = local20
		    manager3.particle = jobHandle
		    manager3.mesh = local20
		    manager3.wind = jobHandle
		    manager3.compute = local20
		    manager3.OnPostUpdate = jobHandle
		    manager3. = jobHandle
		    manager3. = local20
		    manager3. = jobHandle

		    Unity.Jobs.JobHandle jobHandle2 = UnityEngine.Jobs.IJobParallelForTransformExtensions.Schedule<MagicaCloth.PhysicsManagerBoneData/ReadBoneJob1>()
		    compute.jobHandle = constant38
		endif
        
		return

		INSN_1836C97CA:
		ulong local53 = 0
		  = local53.
		  = local53.
		  = local53.
		  = local53.
		  = local53.
		  = local53.
		  = local53.
		  = local53.
		  = local53.

		MagicaCloth.PhysicsManagerCompute compute3 = boneList.Compute
		compute = compute3

		MagicaCloth.PhysicsManagerCompute compute4 = boneList.Compute
		Unity.Jobs.JobHandle jobHandle3 = compute4.jobHandle

		Unity.Jobs.JobHandle jobHandle4 = UnityEngine.Jobs.IJobParallelForTransformExtensions.Schedule<MagicaCloth.PhysicsManagerBoneData/ReadBoneJob0>()
		endwhile
    
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void ReadBoneScaleFromTransform()
		MagicaCloth.FixedTransformAccessArray boneList = this.boneList

		System.Int32 count = boneList.Count

		if (count > 0)
		    MagicaCloth.FixedTransformAccessArray boneList2 = this.boneList
		    ulong local5 = 0
		    System.Int32 nativeLength = boneList2.nativeLength

		    if (nativeLength > 0)
		        MagicaCloth.FixedTransformAccessArray boneList3 = this.boneList

		        UnityEngine.Transform item = boneList3.Item

		        System.Boolean boolean = UnityEngine.Object.op_Implicit(item) //(Object exists)

		        if (boolean != False)
		            MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = this.boneSclList

		            UnityEngine.Vector3 lossyScale = .lossyScale
		            System.Single single = lossyScale.z

		            [instruction error - managed method being called is null]
		              = single.

		            boneSclList.set_Item()
		        endif
                
		        local5 += 1
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void ConvertWorldToLocal()
		MagicaCloth.FixedTransformAccessArray writeBoneList = this.writeBoneList

		System.Int32 count = writeBoneList.Count

		if (count > 0)
		    MagicaCloth.FixedNativeList`1<System.Int32> writeBoneIndexList = this.writeBoneIndexList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = writeBoneIndexList.nativeArray0
		    MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList = this.boneFlagList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = boneFlagList.nativeArray0
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> bonePosList = this.bonePosList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = bonePosList.nativeArray0
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> boneRotList = this.boneRotList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = boneRotList.nativeArray0
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = this.boneSclList
		    Unity.Collections.NativeArray`1<T> nativeArray05 = boneSclList.nativeArray0
		    MagicaCloth.FixedNativeList`1<System.Int32> boneParentIndexList = this.boneParentIndexList
		    Unity.Collections.NativeArray`1<T> nativeArray06 = boneParentIndexList.nativeArray0
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> writeBonePosList = this.writeBonePosList
		    Unity.Collections.NativeArray`1<T> nativeArray07 = writeBonePosList.nativeArray0
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> writeBoneRotList = this.writeBoneRotList
		    Unity.Collections.NativeArray`1<T> nativeArray08 = writeBoneRotList.nativeArray0
		    MagicaCloth.MagicaPhysicsManager manager = this.manager

		    MagicaCloth.PhysicsManagerCompute compute = manager.Compute
		    MagicaCloth.FixedNativeList`1<System.Int32> writeBoneIndexList2 = this.writeBoneIndexList
		    MagicaCloth.MagicaPhysicsManager manager2 = this.manager

		    MagicaCloth.PhysicsManagerCompute compute2 = manager2.Compute
		    Unity.Jobs.JobHandle jobHandle = compute2.jobHandle

		    Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.PhysicsManagerBoneData/ConvertWorldToLocalJob>()
		    compute.jobHandle = constant29
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void WriteBoneToTransform(System.Int32 bufferIndex)
		MagicaCloth.FixedTransformAccessArray writeBoneList = this.writeBoneList

		System.Int32 count = writeBoneList.Count

		if (count > 0)
		    MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList = this.boneFlagList

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToJobArray()
		    MagicaCloth.FixedNativeList`1<System.Int32> writeBoneIndexList = this.writeBoneIndexList

		    Unity.Collections.NativeArray`1<T> nativeArray2 = .ToJobArray()
		    MagicaCloth.FixedNativeList`1<System.Int32> boneParentIndexList = this.boneParentIndexList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = boneParentIndexList.nativeArray0
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> writeBonePosList = this.writeBonePosList

		    Unity.Collections.NativeArray`1<T> nativeArray3 = .ToJobArray()
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> writeBoneRotList = this.writeBoneRotList

		    Unity.Collections.NativeArray`1<T> nativeArray4 = .ToJobArray()
		    MagicaCloth.MagicaPhysicsManager manager = this.manager

		    MagicaCloth.PhysicsManagerCompute compute = manager.Compute
		    MagicaCloth.FixedTransformAccessArray writeBoneList2 = this.writeBoneList
		    MagicaCloth.MagicaPhysicsManager manager2 = this.manager

		    MagicaCloth.PhysicsManagerCompute compute2 = manager2.Compute
		    Unity.Jobs.JobHandle jobHandle = compute2.jobHandle

		    Unity.Jobs.JobHandle jobHandle2 = UnityEngine.Jobs.IJobParallelForTransformExtensions.Schedule<MagicaCloth.PhysicsManagerBoneData/WriteBontToTransformJob2>()
		    compute.jobHandle = constant37
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void CopyBoneBuffer()
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> writeBonePosList = this.writeBonePosList
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> writeBoneRotList = this.writeBoneRotList

		Unity.Collections.NativeArray`1<T> nativeArray = .ToJobArray()
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> writeBoneRotList2 = this.writeBoneRotList

		Unity.Collections.NativeArray`1<T> nativeArray2 = .ToJobArray()
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> writeBonePosList2 = this.writeBonePosList

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.PhysicsManagerBoneData/CopyBoneJob0>()
		MagicaCloth.FixedNativeList`1<System.Int32> writeBoneIndexList = this.writeBoneIndexList

		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> nativeArray3 = writeBonePosList2.ToJobArray()
		MagicaCloth.FixedNativeList`1<System.Int32> writeBoneIndexList2 = this.writeBoneIndexList

		Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.PhysicsManagerBoneData/CopyBoneJob1>()
		MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList = this.boneFlagList

		Unity.Collections.NativeArray`1<System.Int32> nativeArray4 = writeBoneIndexList2.ToJobArray()
		MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList2 = this.boneFlagList

		Unity.Jobs.JobHandle jobHandle3 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.PhysicsManagerBoneData/CopyBoneJob2>()
		MagicaCloth.MagicaPhysicsManager manager = this.manager

		MagicaCloth.PhysicsManagerCompute compute = manager.Compute

		[instruction error - managed method being called is null]
		compute.jobHandle = constant50
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary..ctor()
		this.boneToWriteIndexDict = dictionary

		base..ctor()
		return



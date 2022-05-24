Type: PhysicsManagerWindData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData
	System.Void Create()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData>()

		fixedNativeList..ctor()
		this.windDataList = fixedNativeList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData
	System.Void Dispose()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList = this.windDataList

		if (windDataList != 0)

		    windDataList.Dispose()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData
	System.Int32 CreateWind(MagicaCloth.PhysicsManagerWindData/WindType windType, System.Single main, System.Single turbulence)
		System.Int32 local4 = windType.value__
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList = this.windDataList
		ulong local6 = 0

		System.Int32 int32 = windDataList.Add()

		if (local4 == 1)
		    System.Collections.Generic.List`1<System.Int32> directionalWindList = this.directionalWindList

		    directionalWindList.Add(int32) //(T item)
		endif
        
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData
	System.Void RemoveWind(System.Int32 windId)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList = this.windDataList

		windDataList.Remove(windId) //(Int32 index)
		System.Collections.Generic.List`1<System.Int32> directionalWindList = this.directionalWindList

		System.Boolean boolean = directionalWindList.Remove(windId) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData
	System.Void SetEnable(System.Int32 windId, System.Boolean sw, UnityEngine.Transform target)
		ulong local4 = 0
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList = this.windDataList

		T item = .Item
		  = .

		.SetEnable(sw) //(Boolean sw)

		if (sw == False)

		    MagicaCloth.PhysicsManagerBoneData bone = base.Bone
		    System.Int32 -1 = 4294967295

		    System.Boolean boolean = bone.RemoveBone(local4, -1) //(Int32 boneIndex, Int32 pindex)
		else

		    if ( == 0xFFFFFFFFFFFFFFFF)

		        MagicaCloth.PhysicsManagerBoneData bone2 = base.Bone
		        ulong local16 = 0
		        System.Int32 -1 = 4294967295

		        System.Int32 int32 = bone2.AddBone(target, -1, local16) //(Transform target, Int32 pindex, Boolean addParent)
		    endif
            
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList2 = this.windDataList

		    windDataList2.set_Item()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData
	System.Boolean IsActive(System.Int32 windId)
		ulong local2 = 0
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList = this.windDataList

		T item = .Item
		  = .

		System.Boolean isActive = .IsActive()
		return isActive
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData
	System.Void SetFlag(System.Int32 windId, System.UInt32 flag, System.Boolean sw)
		ulong local4 = 0
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList = this.windDataList

		T item = .Item
		  = .

		.SetFlag(flag, sw) //(UInt32 flag, Boolean sw)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList2 = this.windDataList

		windDataList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData
	System.Void SetParameter(System.Int32 windId, System.Single main, System.Single turbulence)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList = this.windDataList

		T item = .Item
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList2 = this.windDataList
		  = .

		windDataList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData
	System.Int32 get_DirectionalWindId()
		System.Collections.Generic.List`1<System.Int32> directionalWindList = this.directionalWindList
		System.Int32 _size = directionalWindList._size
		return -1
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = directionalWindList._items
		return _items
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData
	System.Void UpdateWind()
		MagicaCloth.MagicaPhysicsManager manager = this.manager
		ulong local2 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		ulong local4 = 0

		System.Single time = UnityEngine.Time.time

		MagicaCloth.PhysicsManagerBoneData bone = base.Bone
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> bonePosList = bone.bonePosList
		Unity.Collections.NativeArray`1<T> nativeArray0 = bonePosList.nativeArray0

		MagicaCloth.PhysicsManagerBoneData bone2 = base.Bone
		MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> boneRotList = bone2.boneRotList
		Unity.Collections.NativeArray`1<T> nativeArray02 = boneRotList.nativeArray0
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList = this.windDataList
		Unity.Collections.NativeArray`1<T> nativeArray03 = windDataList.nativeArray0

		MagicaCloth.PhysicsManagerCompute compute = base.Compute
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerWindData/WindData> windDataList2 = this.windDataList

		MagicaCloth.PhysicsManagerCompute compute2 = base.Compute
		Unity.Jobs.JobHandle jobHandle = compute2.jobHandle

		Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.PhysicsManagerWindData/UpdateWindJob>()
		compute.jobHandle = constant25
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerWindData
	System.Void .ctor()
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		this.directionalWindList = list

		base..ctor()
		return



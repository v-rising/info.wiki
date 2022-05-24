Type: HybridModelBoneSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelBoneSystem
	System.Void AddDependency(Unity.Jobs.JobHandle dependency)
		Unity.Jobs.JobHandle _Dependency = this._Dependency

		[instruction error - managed method being called is null]
		this._Dependency = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelBoneSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local2 = 0
		this.BoneRequests = local1
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this.BoneResults = local2

		Unity.Entities.World world = base.World

		ProjectM.Hybrid.HybridModelSystem existingSystem = world.GetExistingSystem<ProjectM.Hybrid.HybridModelSystem>()
		this._HybridModelSystem = existingSystem
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelBoneSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelBoneSystem
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local2 = 0

		.Complete()
		ProjectM.Hybrid.HybridModelSystem _HybridModelSystem = this._HybridModelSystem
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject = _HybridModelSystem._EntityToGameObject

		System.Int32 length = .Length

		.ResizeUninitialized(length) //(Int32 length)

		System.Int32 length2 = .Length

		if (length2 > 0)

		    T item = .Item
		      = .
		    Unity.Mathematics.float4x4 identity = Unity.Mathematics.float4x4.identity
		      = .
		      = .
		      = .

		    System.Boolean boolean = _EntityToGameObject.TryGetValue(local2, local2) //(TKey key, TValue& value)

		    if (boolean == False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.LocalToWorld>(entityManager, local2, local1) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean2 == False)
                    goto INSN_184AC6A41
                endif
		    else

		        System.Boolean boolean3 = _EntityToGameObject.TryGetComponent<ProjectM.Hybrid.HybridModelBonesComponent>(local2) //(T& component)

		        if (boolean3 != False)
		            ulong local15 = 0

		            if (local15 >= _EntityToGameObject)
                        goto INSN_184AC6986
                    endif
		            System.Int32 2 = 2
		             += 2
		            local15 += 1
		        endwhile
                
		        goto INSN_184AC6AD9
                
		        local15 += local15

		        UnityEngine.Matrix4x4 localToWorldMatrix = .localToWorldMatrix
		        System.Single single = localToWorldMatrix.m01
		        System.Single single2 = localToWorldMatrix.m02
		        System.Single single3 = localToWorldMatrix.m03

		        Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		    else

		        UnityEngine.Transform transform = _EntityToGameObject.transform

		        UnityEngine.Matrix4x4 localToWorldMatrix2 = _EntityToGameObject.localToWorldMatrix
		        System.Single single4 = localToWorldMatrix2.m01
		        System.Single single5 = localToWorldMatrix2.m02
		        System.Single single6 = localToWorldMatrix2.m03
		        ulong local35 = 0

		        Unity.Mathematics.float4x4 float4x42 = Unity.Mathematics.float4x4.op_Implicit()

		        INSN_184AC6A41:
		    endif
            

		    .set_Item(local2, local35) //(Int32 index, T value)
		    local2 += 1

		    System.Int32 length3 = .Length
		endif
        

		.Clear()
		return

		INSN_184AC6AD9:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelBoneSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelBoneSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return



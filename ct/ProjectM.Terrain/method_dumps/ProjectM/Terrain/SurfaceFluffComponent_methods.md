Type: SurfaceFluffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffComponent
	Unity.Mathematics.int2 GetRootBoundsSize()
		Unity.Mathematics.int2 rootBoundsSize = this.RootBoundsSize
		if (rootBoundsSize <= ) System.Int32 local2 = this.RootBoundsSize.y
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffComponent
	Unity.Mathematics.int2 GetExtendBoundsSize()
		Unity.Mathematics.int2 extendBoundsSize = this.ExtendBoundsSize
		if (extendBoundsSize <= ) System.Int32 local2 = this.ExtendBoundsSize.y
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffComponent
	System.Boolean CanBatch()

		UnityEngine.MeshRenderer component = base.GetComponent<UnityEngine.MeshRenderer>()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local3) //(Object x, Object y)

		if (boolean == False)
		    System.String[] fluffShaderName = ProjectM.Terrain.SurfaceFluffComponent.FluffShaderName

		    UnityEngine.Material sharedMaterial = component.GetSharedMaterial()

		    UnityEngine.Shader shader = sharedMaterial.shader

		    System.String name = shader.name

		    System.Boolean boolean2 = System.Linq.Enumerable.Contains<System.String>(fluffShaderName, name) //(IEnumerable`1 source, TSource value)

		    if (boolean2 != False)

		        UnityEngine.MeshFilter component2 = base.GetComponent<UnityEngine.MeshFilter>()

		        UnityEngine.Mesh sharedMesh = component2.sharedMesh
		        ulong local17 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(sharedMesh, local17) //(Object x, Object y)

		        if (boolean3 == False)

		            UnityEngine.Mesh sharedMesh2 = component2.sharedMesh

		            System.Int32 vertexCount = sharedMesh2.vertexCount
		            return True
		        endif
                
		        ulong local23 = 0
		        return local23
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffComponent
	System.Void OnDrawGizmosSelected()
		ulong local1 = 0

		[instruction error - managed method being called is null]

		if ( != 0)
		    Unity.Mathematics.int2 rootBoundsSize = this.RootBoundsSize
		    if (rootBoundsSize <= ) System.Int32 local3 = this.RootBoundsSize.y
		    System.Int32 local5 = local3 - 1
		    local1 -= local5
		    Unity.Mathematics.int2 extendBoundsSize = this.ExtendBoundsSize
		    System.Int32 -2 = 4294967294
		     += -2
		    System.Int32 -1 = 4294967295
		    local1 += -1
		    if (extendBoundsSize <= ) System.Int32 local7 = this.ExtendBoundsSize.y
		    System.Int32 local8 = local7 - 1
		    local1 -= local8
		    System.Int32 -2 = 4294967294
		     += -2
		    System.Int32 -1 = 4294967295
		    local1 += -1

		    Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToLocal(local1) //(int2 tile)

		    Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()

		    Unity.Mathematics.float2 float22 = ProjectM.Tiles.SpaceConversion.TileToLocal(local1) //(int2 tile)

		    Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()
		    ulong local20 = 0

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    ulong local23 = 0

		    Unity.Mathematics.float3 float33 = Unity.Mathematics.float3.op_UnaryPlus(local1) //(float3 val)
		    System.Single single = float33.z

		    single..ctor(local20, local23) //(Vector3 center, Vector3 size)
		    ulong local29 = 0

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    ulong local31 = 0

		    [instruction error - managed method being called is null]
		    System.Single single2 = zero2.z

		    single2..ctor(local29, local31) //(Vector3 center, Vector3 size)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffComponent
	static System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, ProjectM.ContentTesting.TestGroupFlags groupsToTest, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffComponent
	System.Void .ctor()
		this.RootBoundsSize = local1
		this.ExtendBoundsSize = local4
		this.MinScale = 1
		this.MaxScale = 1

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffComponent
	static System.Void .cctor()

		if (constant1 == 0)
		endif
        
		System.String[] local0 = new System.String[4]

		if ("Shader Graphs/Shader_MasterLit" == 0)
            goto INSN_182A28696
        endif

		if ("Shader Graphs/Shader_MasterLit" == 0)
            goto INSN_182A2879F
        endif

		INSN_182A28696:
		local0[0] = "Shader Graphs/Shader_MasterLit"

		if ("Shader Graphs/Shader_MasterLit_TerrainBlending" == 0)
            goto INSN_182A286DA
        endif

		if ("Shader Graphs/Shader_MasterLit_TerrainBlending" == 0)
            goto INSN_182A287BF
        endif

		INSN_182A286DA:
		local0[1] = "Shader Graphs/Shader_MasterLit_TerrainBlending"

		if ("Shader Graphs/Shader_Fluff" == 0)
            goto INSN_182A2871E
        endif

		if ("Shader Graphs/Shader_Fluff" == 0)
            goto INSN_182A287DF
        endif

		INSN_182A2871E:
		local0[2] = "Shader Graphs/Shader_Fluff"

		if ("Shader Graphs/Shader_Fluff_Grass" == 0)
            goto INSN_182A28762
        endif

		if ("Shader Graphs/Shader_Fluff_Grass" == 0)
            goto INSN_182A287FF
        endif

		INSN_182A28762:
		local0[3] = "Shader Graphs/Shader_Fluff_Grass"
		ProjectM.Terrain.SurfaceFluffComponent.FluffShaderName = local0
		throw new System.NullReferenceException()

		INSN_182A2879F:

		INSN_182A287BF:

		INSN_182A287DF:

		INSN_182A287FF:



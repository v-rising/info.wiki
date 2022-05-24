Type: MaterialPool


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPool
	System.Void .ctor()

		base..ctor()
		System.Collections.Generic.Stack`1<UnityEngine.Material> stack = new System.Collections.Generic.Stack`1<UnityEngine.Material>()

		stack..ctor()
		this._MaterialPool = stack



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPool
	UnityEngine.Material GetMaterialCopy(UnityEngine.Material sourceMaterial)
		UnityEngine.Material material = new UnityEngine.Material()

		material..ctor(sourceMaterial) //(Material source)
		return material



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPool
	System.Void ReturnMaterial(UnityEngine.Material material)
		System.Collections.Generic.Stack`1<UnityEngine.Material> _MaterialPool = this._MaterialPool

		_MaterialPool.Push(material) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPool
	static System.Void CopyNormalMap(UnityEngine.Material source, UnityEngine.Material destination)
		System.Int32 normalMap = ProjectM.Sequencer.MaterialPool.NormalMap

		System.Boolean boolean = source.HasProperty(normalMap) //(Int32 nameID)

		if (boolean != False)
		    System.Int32 normalMap2 = ProjectM.Sequencer.MaterialPool.NormalMap

		    System.Boolean boolean2 = destination.HasProperty(normalMap2) //(Int32 nameID)

		    if (boolean2 != False)
		        System.Int32 normalMap3 = ProjectM.Sequencer.MaterialPool.NormalMap
		        normalMap2 = normalMap3

		        UnityEngine.Texture textureImpl = source.GetTextureImpl(normalMap2) //(Int32 name)
		        normalMap2 = normalMap3

		        destination.SetTextureImpl(normalMap2, textureImpl) //(Int32 name, Texture value)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPool
	static System.Void CopyBaseMap(UnityEngine.Material source, UnityEngine.Material destination)

		if (constant1 == 0)
		endif
        
		System.Int32 baseColorMap = ProjectM.Sequencer.MaterialPool.BaseColorMap

		System.Boolean boolean = source.HasProperty(baseColorMap) //(Int32 nameID)

		if (boolean == False)
            goto INSN_184C2C069
        endif
		System.Int32 baseColorMap2 = ProjectM.Sequencer.MaterialPool.BaseColorMap

		System.Boolean boolean2 = destination.HasProperty(baseColorMap2) //(Int32 nameID)

		if (boolean2 == False)
            goto INSN_184C2C069
        endif
		System.Int32 baseColorMap3 = ProjectM.Sequencer.MaterialPool.BaseColorMap
		baseColorMap2 = baseColorMap3

		UnityEngine.Texture textureImpl = source.GetTextureImpl(baseColorMap2) //(Int32 name)
		baseColorMap2 = baseColorMap3

		destination.SetTextureImpl(baseColorMap2, textureImpl) //(Int32 name, Texture value)

		INSN_184C2C069:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPool
	System.Void Cleanup()
		System.Collections.Generic.Stack`1<UnityEngine.Material> _MaterialPool = this._MaterialPool

		while ( > 0)

		    UnityEngine.Material material = _MaterialPool.Pop()

		    UnityEngine.Object.Destroy(material) //(Object obj)
		    System.Collections.Generic.Stack`1<UnityEngine.Material> _MaterialPool2 = this._MaterialPool
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPool
	static System.Void .cctor()

		System.Int32 int32 = UnityEngine.Shader.PropertyToID("_NormalMap") //(String name)
		ProjectM.Sequencer.MaterialPool.NormalMap = int32

		System.Int32 int322 = UnityEngine.Shader.PropertyToID("_BaseColorMap") //(String name)
		ProjectM.Sequencer.MaterialPool.BaseColorMap = int322
		return



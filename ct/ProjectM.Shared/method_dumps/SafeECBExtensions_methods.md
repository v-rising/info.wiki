Type: SafeECBExtensions


	Generated Pseudocode:

	Declaring Type: SafeECBExtensions
	static EntityCommandBufferSafe CreateCommandBufferSafe(Unity.Entities.EntityCommandBufferSystem system)

		Unity.Entities.EntityCommandBuffer entityCommandBuffer = .CreateCommandBuffer()
		system. = constant3
		return system
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SafeECBExtensions
	static EntityCommandBufferSafe AsSafe(Unity.Entities.EntityCommandBuffer ecb)
		ecb.m_Data = constant1
		return ecb



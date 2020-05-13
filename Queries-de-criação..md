Mutation que cria EPI's no sistema:
```
mutation{
  createPersonalProtectiveEquipment(input:{
    name:"Some name"
    equipmentModel:"Some model"
    serialNumber:"Some serial number"
    description:"Some description"
  }){
    personalProtectiveEquipment{
      id
      name
      equipmentModel
      serialNumber
      description
    }
  }
}
```

Mutation que cria equipamentos da atividate:
```
mutation{
  createJobEquipment(input:{
    name:"Some name"
    description:"Some description"
    equipmentModel:"Some model"
    serialNumber:"Some serial number"
  }){
    jobEquipment{
      id
      name
      equipmentModel
      serialNumber
      description
    }
  }
}
```

Mutation que cria o tipo de atividade:
```
mutation{
  createJobGroup(input:{
    name:"Some name"
    description:"Some description"
  }){
    jobGroup{
      id
      name
      description
    }
  }
}
```

Mutation que cria a atividade:
```
mutation{
   createJob(input:{
    name:"Some name",
    perMeter:true 'or' false
    valuePerMeter:Some float value
    jobGroupId:"Some job group id"
    jobEquipmentId:"Some job equipment id"
    hasPpe:false 'or' false
    ppeId:"Some personal protective equipment id"
  }){
    job{
      id
      name
      perMeter
      valuePerMeter
      jobGroup{
        id
        name
        description
      }
      jobEquipment{
        id
        name
        equipmentModel
        serialNumber
        description
      }
      hasPpe
      ppe{
        id
        name
        equipmentModel
        serialNumber
        description
      }      
    }
  }
}
```

Mutation que cria uma ordem de serviço:
```
mutation{
  createServiceOrder(input:{
    title:"Some title"
    description:"Some description"
    perMeter:Some boolean
    jobId:"Some job id"
  }){
    serviceOrder{
      id
      title
      description
      openDate
      perMeter
      jobId{
        id
        name
        perMeter
        valuePerMeter
        jobGroup{
          id
          name
          description
        }
        hasPpe
        ppe{
          id
          name
          equipmentModel
          serialNumber
          description
        }
        jobEquipment{
          id
          name
          equipmentModel
          serialNumber
          description
        }
      }
    }
  }
}
```
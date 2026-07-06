<template>
  <div>
    <div style="text-align: center;font-size: 30px;margin-bottom: 20px;font-weight: bold" > FastAPI + Vue3 </div>
    <div style="text-align: center;margin-bottom: 50px;font-size: 18px"> 控制系统 </div>
    <div style="width:70%;margin: 30px auto " >
      <div>
        <el-input clearable @clear="load()" v-model="data.name"  style="width: 240px" placeholder="请输入姓名查询" ></el-input>
        <el-input clearable @clear="load()" v-model="data.no"  style="width: 240px" placeholder="请输入学号查询" ></el-input>
        <el-button type="info" @click="load()" style="margin-left: 10px;margin-right: 10px">搜索</el-button>
        <el-button type="success" @click="handleAdd" >新增</el-button>
      </div>
        <div>
        <el-table :data="data.tableData" style="width: 100%">
          <el-table-column prop="no" label="学号"  />
          <el-table-column prop="name" label="姓名"  />
          <el-table-column prop="clazz" label="班级" />
          <el-table-column prop="major" label="专业" />
          <el-table-column prop="college" label="学院" />
          <el-table-column prop="phone" label="手机" />
          <el-table-column prop="email" label="邮箱" />
          <el-table-column prop="address" label="地址" />
          <el-table-column label="操作" >
            <template #default="scope">
              <el-button link type="primary" size="small" @click="handleEdit(scope.row)"> 编辑 </el-button>
              <el-button link type="primary" size="small" @click="remove()"> 删除 </el-button>
            </template>
          </el-table-column>
        </el-table>
      </div>
      <div style="margin-top: 10px">
        <el-pagination background layout="total, prev, pager, next" v-on:current-change="load()" v-model:current-page="data.pageNum"
                       v-model:page-size="data.pageSize" :total="data.total" />
      </div>
    </div>
  </div>
</template>


<script setup lang="ts">
import {reactive} from "vue";
import axios from "axios";

const data = reactive({
  name: null,
  no: null,
  pageNum:1,
  pageSize:5,
  total: 0,
  tableData:[] as Array<{
    no: string
    name: string
    clazz: string
    major: string
    college: string
    phone: string
    email: string
    address: string
  }>

})
const ip = "/api"
const handleAdd = () =>{

}

const handleEdit = (row:any) => {
  console.log(row)
}

const remove = () => {
  //根据id删除数据
}

const load = () => {
  axios.get(ip + '/student/selectPage', {
    params:{
      pageNum: data.pageNum,
      pageSize: data.pageSize,
      name: data.name,
      no: data.no
    }
  }).then(res => {
    console.log(res.data)
    data.tableData = res.data.list
    data.total = res.data.total
  })
}

load()//加载数据
</script>


<style scoped></style>

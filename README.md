<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>記事本</title>

    <!-- Bootstrap 4 CSS 的 CDN -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.1.1/css/bootstrap.min.css"
        integrity="sha384-WskhaSGFgHYWDcbwN70/dfYBj47jz9qbsMId/iRN3ewGhXQFZCSftd1LZCfmhktB" crossorigin="anonymous">

    <style>
        body {
            font-family: Microsoft JhengHei;
        }

        .btn-circle {
            width: 30px;
            height: 30px;
            padding: 6px 0px;
            border-radius: 15px;
            text-align: center;
            font-size: 12px;
            line-height: 1.42857;
        }
    </style>
</head>

<body>
    <!-- Vue實例的掛載點 -->
    <div id="app">
        <div class="jumbotron jumbotron-fluid">
            <div class="container text-center">
                <h1 class="display-4">簡易記事本</h1>
                <p class="lead">透過左側的新增，右側列清單及刪除功能來管理記事</p>
            </div>
        </div>
        <div class="container-fluid mt-4">
            <div class="row">
                <div class="col-4">
                    <div class="card text-center">
                        <div class="card-header">
                            <h3>新增記事</h3>
                        </div>
                        <div class="card-body">
                            <div class="input-group mb-3">
                                <div class="input-group-prepend">
                                    <span class="input-group-text" id="basic-addon1">摘要</span>
                                </div>
                                <input type="text" class="form-control" v-model="newNote.name"
                                    placeholder="請填入記事摘要" aria-label="Username" aria-describedby="basic-addon1">
                            </div>
                            <div class="input-group mb-3">
                                <div class="input-group-prepend">
                                    <span class="input-group-text" id="basic-addon1">內容</span>
                                </div>
                                <input type="text" class="form-control" v-model="newNote.content"
                                    placeholder="請輸入記事內容" aria-label="Username" aria-describedby="basic-addon1">
                            </div>
                            <a href="#" class="btn btn-primary" @click="addNote">新增</a>
                        </div>
                    </div>
                </div>
                <div class="col">
                    <h3 class='text-center'>清單</h3>
                    <table class="table table-striped">
                        <thead>
                            <tr class="text-center">
                                <th>名稱</th>
                                <th>內容</th>
                                <th colspan="2">操作</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr v-for="note in notes" :key="note.created">
                                <td>{{note.name}}</td>
                                <td>{{note.content}}</td>
                                <td>{{note.done}}</td>
                                <td class="text-center">
                                    <button type='button' class='btn btn-success btn-sm btn-circle' @click="deleteNote(note)">X</button>
                                    <button type='button' class='btn btn-danger btn-sm btn-circle' @click="deleteNote(note)">X</button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

    <!-- Vue 的 CDN -->
    <script src="https://cdn.jsdelivr.net/npm/vue@3"></script>

    <!-- Bootstrap 4 JavaScript 的 CDN -->
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js"
        integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo"
        crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.3/umd/popper.min.js"
        integrity="sha384-ZMP7rVo3mIykV+2+9J3UJ46jBk0WLaUAdn689aCwoqbBJiSnjAK/l8WvCWPIPm49"
        crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/js/bootstrap.min.js"
        integrity="sha384-ChfqqxuZUCnJSK3+MXmPNIyE6ZbWh2IMqE241rYiqJxyMiZ6OW/JmZQ5stwEULTy"
        crossorigin="anonymous"></script>

    <!-- Vue實例的程式碼 -->
    <script>
        const { createApp, ref, watch } = Vue;

        createApp({
            setup() {
                // 使用 ref 創建響應式的基本類型值
                const newNote = ref({
                    name: "",
                    content: ""
                });

                const notes = ref(JSON.parse(localStorage.getItem("notes")) || []);

                // 監聽 notes 的變化並保存到 localStorage
                watch(notes, (newVal) => {
                    localStorage.setItem("notes", JSON.stringify(newVal));
                }, { deep: true });

                // 新增記事
                const addNote = () => {
                    if (newNote.value.name.trim().length == 0 || newNote.value.content.trim().length == 0) {
                        alert("請一定要輸入資料喔");
                        return;
                    }
                    const note = {
                        name: newNote.value.name,
                        content: newNote.value.content,
                        done:false,
                        created: new Date()
                    };
                    notes.value.push(note);
                    newNote.value.name = "";
                    newNote.value.content = "";
                };

                // 刪除記事
                const deleteNote = (note) => {
                    if (confirm("你確定要刪除記事嗎?")) {
                        const index = notes.value.indexOf(note);
                        if (index !== -1) {
                            notes.value.splice(index, 1);
                        }
                    }
                };

                //完成記事
                const toggleDone = (note)=>{
                    note.done = !note.done;
                }

                return {
                    newNote,
                    notes,
                    addNote,
                    deleteNote
                };
            }
        }).mount('#app');
    </script>
</body>

</html>

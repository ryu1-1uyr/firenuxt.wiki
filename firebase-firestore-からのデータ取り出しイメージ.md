      async getSampleData () {


        const db =  firebase.firestore()
        db.collection("users").get().then((querySnapshot) => {
          querySnapshot.forEach((doc) => {
            console.log(doc.data());
          });
        })

        // db.collection("users").add({
        //   first: "Ada",
        //   last: "Lovelace",
        //   born: 1815
        // }) データ追加のイメージ
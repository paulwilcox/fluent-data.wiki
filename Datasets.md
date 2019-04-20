A **dataset** is an array of objects with named properties, such as:

    let students = [
        { id: "a", name: "Andrea" },
        { id: "b", name: "Becky" },
        { id: "c", name: "Colin" }
    ],

or 

    let scores = [
        {id: 1, student: "a", score: 5 },
        {id: 2, student: "b", score: 7 },
        {id: 3, student: "c", score: 10 },
        {id: 4, student: "a", score: 0 },
        {id: 5, student: "b", score: 6 },
        {id: 6, student: "c", score: 9 }
    ].

OneQuery can work with plain-old-javascript structures such as above.  It can also work with IndexedDB tables.  *A goal in the future is to get it to work with server-side persistence from Node.js.*

For consistency with example/data.js, we will create a single "database" object to house our datasets, though this is by no means necessary:

    let datasets = { students, scores }.
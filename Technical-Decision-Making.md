<h1 align="center"><img src="https://img.shields.io/badge/-React%20Query-FF4154?style=for-the-badge&logo=react%20query&logoColor=white"></h1>

**1.react query 란?** <br/>
`데이터페칭`, `캐싱`, `동기화`, `서버 데이터 업데이트` 등을 쉽게 관리하게 해주는 리액트 라이브러리 입니다.

**2.기존에 주로 사용하던 `redux` 대신 `react query`를 선택한 이유** <br/>
서버 데이터와 클라이언트 데이터를 분리하여 효율적으로 관리하기 위함입니다.
`redux` 사용 시 서버 데이터를 관리하기 위해서는 `redux-toolkit`과 함께 사용하였는데 서버의 응답을 `Store`에 저장할 필요가 없는 상황에서도 구조화를 위해 `Action Types`, `Actions`, `Reducer`를 만들어야 했고, 불필요한 Action 호출, 캐싱 처리가 발생하여 이로인해 `redux`를 활용하기 위한 보일러 플레이트가 비대해진다고 생각했기 때문입니다.

반면 `react query` 사용 시 보일러 플레이트가 비교적 줄어들고, 캐싱 처리와 에러 핸들링이 간단해지며 많은 옵션들을 제공하여 직접 작성하던 로직을 간소화 할 수 있다는 특징에 선택하게 되었습니다.

--------------------------------------

<h1 align="center"><img src="https://img.shields.io/badge/RECOIL-2a60df?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB2ZXJzaW9uPSIxLjAiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyINCiB3aWR0aD0iMjAwLjAwMDAwMHB0IiBoZWlnaHQ9IjIwMC4wMDAwMDBwdCIgdmlld0JveD0iMCAwIDIwMC4wMDAwMDAgMjAwLjAwMDAwMCINCiBwcmVzZXJ2ZUFzcGVjdFJhdGlvPSJ4TWlkWU1pZCBtZWV0Ij4NCg0KPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMC4wMDAwMDAsMjAwLjAwMDAwMCkgc2NhbGUoMC4xMDAwMDAsLTAuMTAwMDAwKSINCmZpbGw9IiNmZmZmZmYiIHN0cm9rZT0ibm9uZSI+DQo8cGF0aCBkPSJNOTUwIDE4NzkgYy0xMDIgLTQxIC0xMjggLTE3NSAtNDYgLTI0NiAyOSAtMjcgMzQgLTM3IDM4IC05NCAzIC0zNg0KMTUgLTgzIDI2IC0xMDUgMzggLTc0IDEyNCAtMTM0IDE5NSAtMTM0IDM0IDAgNzQgLTI5IDkyIC02NiAxNCAtMzEgMTUgLTQzIDYNCi03NSAtMjIgLTc0IC02NSAtODkgLTMwMSAtMTEwIC0xNjUgLTE0IC0yMjMgLTM0IC0yNzggLTkzIC0xMjQgLTEzNCAtNTAgLTMzOA0KMTMzIC0zNzIgODYgLTE1IDEyMSAtNDkgMTMxIC0xMjcgNyAtNDYgNiAtNDkgLTM0IC04MyAtNzQgLTYzIC03OCAtMTYxIC04DQotMjIyIDY0IC01NiAxNDkgLTUxIDIwNSAxMyA1NSA2NCA1MCAxNDcgLTEzIDIwMyAtMjkgMjUgLTM0IDM2IC0zOSA5MSAtMTENCjEyMyAtODMgMjA5IC0xOTQgMjMxIC03MyAxNSAtMTAxIDMzIC0xMTkgNzcgLTIwIDQ3IC0xMCA4NiAzMSAxMjIgMzggMzMgNDUNCjM0IDI2NyA1NiAyMDIgMjAgMjY4IDUxIDMxNCAxNDkgNjYgMTQxIC0xNSAyODUgLTE3NyAzMTYgLTU5IDExIC05NCAzOCAtMTE1DQo4NyAtMjUgNTkgLTE4IDkyIDI2IDEzMCAyNiAyMiA0MyA0OCA1MCA3NCAzMSAxMTQgLTgzIDIyMCAtMTkwIDE3OHoiLz4NCjxwYXRoIGQ9Ik02MzQgMTQxMSBjMTIgLTg4IDQ1IC0xNTAgMTMwIC0yNDEgbDQ4IC01MSA2OCA3IDY5IDYgLTg5IDEwMCBjLTcwDQo3NyAtOTMgMTExIC0xMDUgMTUxIC04IDI4IC0xNSA1NyAtMTUgNjQgMCA5IC0xNiAxMyAtNTYgMTMgbC01NyAwIDcgLTQ5eiIvPg0KPHBhdGggZD0iTTExMDMgODczIGMtMjkgLTIgLTUzIC03IC01MyAtMTEgMCAtNCAzNCAtNDQgNzUgLTkwIDgwIC04OCAxMDkNCi0xMzYgMTIwIC0xOTUgbDcgLTM3IDU0IDAgYzUwIDAgNTQgMiA1NCAyNCAwIDQyIC0zNyAxNDUgLTY2IDE4NCAtNDAgNTUgLTExNw0KMTMyIC0xMjkgMTMwIC01IC0xIC0zNCAtMyAtNjIgLTV6Ii8+DQo8L2c+DQo8L3N2Zz4=&logoColor=ffffff"></h1>

**recoil을 선택한 이유** <br/>
`react query` 로 서버 데이터를 관리하기로 하였으므로 클라이언트 데이터를 관리할 라이브러리가 필요했습니다.
redux, mobx, recoil 중 무엇보다 전역 상태 관리가 쉽고 간결하여 새로 도전하기에 부담스럽지 않은 `recoil`로 선택하였습니다.

--------------------------------------

<h1 align="center"><img src="https://img.shields.io/badge/axios-5A29E4?style=for-the-badge&logo=axios&logoColor=ffffff"/></h1>

**Axios vs Fetch** <br/>
-Axios를 사용하면 응답 데이터를 별도의 변환 없이 기본적으로 JSON 타입으로 사용할 수 있습니다.<br/>
-Axios의 promise는 상태코드가 2xx의 범위를 넘어가면 `reject`합니다. 에러 객체에 `response` 또는 `request` 프로퍼티가 포함되어 있는지 확인하여 에러에 대한 자세한 정보를 확인할 수 있습니다.

따라서, Axios가 Fetch에서는 지원하지 않는 기능을 더 많이 내장하고 있다고 생각하여, 사용하기 간편하다고 판단한 `Axios`를 선택하였습니다.

--------------------------------------

<h1 align="center"><img src="https://img.shields.io/badge/styled--components-DB7093?style=for-the-badge&logo=styled-components&logoColor=white"/></h1>

**Styled-components 선택 이유** <br/>
-`css`파일을 따로 사용 할 시 유지보수가 쉽지 않고 프로젝트 스코프가 커질 수록 네이밍에 소요되는 시간이 많다고 판단하였습니다.<br/>
-`inline-style`사용 시 코드가 깔끔하지 못하고 미디어 쿼리, 가상선택자를 사용할 수 없어 불편하다고 판단하였습니다.<br/>
-`CSS-in-JS` 방식인 `styled-components` 사용 시 특정 파일 내에서만 사용하거나, JS처럼 의존성을 관리할 수 있으므로 네이밍 문제와 코드 유지보수 문제가 해결된다고 판단하였습니다.<br/>
-또한 `props` 정보를 받을 수 있어서 조건부 스타일링에 용이합니다.

--------------------------------------

<h1 align="center"><img src="https://img.shields.io/badge/socket.io client-010101?style=for-the-badge&logo=socket.io&logoColor=ffffff"/></h1>

**socket.io client 선택 이유** <br/>

-관리자와의 1대1 연결을 하기 위해 사용자마다 고유의 방이 필요하여 방 개념이 도입되어있고, 사용자들을 관리해야 했기 때문에 socket.io를 선택했습니다.<br/>
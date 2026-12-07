# Comenzi Git
Exemplu pentru publicarea inițială dintr-un director local, într-un repository gol:
```bash
git init
git add .
git commit -m "Adauga documentatia studiului"
git branch -M main
git remote add origin https://github.com/ceitimelecavasile-rgb/gestionare-cheltuieli-personale.git
git push -u origin main
```
Pentru repository-ul deja populat, folosește git clone, apoi git add, git commit și git push. Comenzile sunt instrucțiuni, nu un jurnal al comenzilor executate; publicarea prin integrare utilizează API-ul GitHub.

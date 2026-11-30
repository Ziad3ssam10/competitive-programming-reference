``` cpp
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>

using namespace std;
using namespace __gnu_pbds;
template<typename T>
using orderedset = tree<T, null_type, less<T>, rb_tree_tag, tree_order_statistics_node_update>;
#define ll long long
#define int long long
#define ld long double
#define endl '\n'
#define fast_io                      \
    ios_base::sync_with_stdio(0); \
    cin.tie(0);                   \
    cout.tie(0);

void files() {
#ifndef ONLINE_JUDGE
    freopen("in.txt", "r", stdin);
    freopen("out.txt", "w", stdout);
#endif
}

struct DSU {
    vector<int> par, sz, w;
    vector<array<int, 3> > op;
    bool flag;

    DSU() {
    }

    DSU(int n) {
        par.resize(n + 1);
        sz.resize(n + 1);
        w.resize(n + 1);
        flag = true;
        for (int i = 1; i <= n; i++) {
            par[i] = i;
            sz[i] = 1;
            w[i] = 0;
        }
    }

    bool is_bipartite() {
        return flag;
    }

    pair<int, int> find(int u) {
        int ans = 0;
        while (par[u] != u) {
            ans ^= w[u];
            u = par[u];
        }
        return make_pair(u, ans);
    }

    bool merge(int u, int v) {
        auto pu = find(u), pv = find(v);
        u = pu.first;
        v = pv.first;
        int last = flag;
        int z = pu.second ^ pv.second ^ 1;
        if (u == v) {
            if (z) {
                flag = false;
            }
            op.push_back({-1, -1, last});
            return false;
        }
        if (sz[u] > sz[v]) {
            swap(u, v);
        }
        op.push_back({u, w[u], last});
        par[u] = v;
        w[u] = z;
        sz[v] += sz[u];
        return true;
    }

    void undo() {
        assert(!op.empty());
        auto x = op.back();
        flag = x[2];
        int u = x[0];
        if (u != -1) {
            sz[par[u]] -= sz[u];
            par[u] = u;
            w[u] = x[1];
        }
        op.pop_back();
    }
};

struct update {
    bool type;
    int x, y;

    update(int _x, int _y) {
        x = _x;
        y = _y;
        type = 0;
    }
};

struct DSUQueue {
    DSU D;
    vector<update> S;

    DSUQueue(int n) {
        D = DSU(n);
    }

    void push(update u) {
        D.merge(u.x, u.y);
        S.push_back(u);
    }

    void pop() {
        assert(!S.empty());
        vector<update> t[2];
        do {
            t[S.back().type].push_back(S.back());
            S.pop_back();
            D.undo();
        } while (t[1].size() < t[0].size() && !S.empty());
        if (t[1].empty()) {
            for (auto &u: t[0]) {
                u.type = 1;
                push(u);
            }
        } else {
            for (int i: {0, 1}) {
                reverse(t[i].begin(), t[i].end());
                for (auto &u: t[i]) push(u);
            }
        }
        S.pop_back();
        D.undo();
    }

    bool is_bipartite() {
        return D.is_bipartite();
    }
};

void solve(int tc) {
    int n, m, q;
    cin >> n >> m >> q;
    vector<int> ans(m + 5);
    vector<pair<int, int>> edges(m);
    for (auto &[u, v] : edges) cin >> u >> v;
    DSUQueue que(n);
    for (int i = 0; i < m; i++) {
        auto [u, v] = edges[i];
        que.push(update(u, v));
    }
    for (int l = 0, r = 0; l < m; l++) {
        while (r < l or (!que.is_bipartite() and r < m)) {
            que.pop();
            r++;
        }
        if (que.is_bipartite()) ans[l] = r - 1;
        else ans[l] = m + 1;
        auto [u, v] = edges[l];
        que.push(update(u, v));
    }
    while (q--) {
        int l, r;
        cin >> l >> r;
        l--, r--;
        if (ans[l] <= r) cout << "NO\n";
        else cout << "YES\n";
    }
}


signed main() {
    fast_io
    files();
    int t = 1;
    int tc = 1;
    while (t--)
        solve(tc++);
}
 ```
